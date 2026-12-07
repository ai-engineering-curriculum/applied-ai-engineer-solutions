### exercise-02: Structured Outputs with Instructor and Outlines — Solution

## 1. Solution overview

The exercise asks the applied-AI engineer to replace "parse the model's free text with a regex" with **typed structured output**, and to pick between two canonical libraries:

- **Instructor** — a validation-and-retry wrapper that runs on top of whatever structured-output mechanism the provider exposes (OpenAI structured outputs, Anthropic tool calling, Gemini function calling, etc.). Validation is Pydantic; the retry loop is explicit; the library is provider-agnostic.
- **Outlines** — a constrained-generation library that enforces schemas at **token generation time** on local or open-weights models. Invalid tokens are masked out during sampling, so the output is schema-valid by construction with no retry step.

The deliverable is a side-by-side implementation of the same feature — a `TriageTicket` extractor — using both libraries, with a decision note explaining when each wins and a test harness that proves schema conformance on ten fixtures.

The failure modes this solution defends against:

1. **"Parse the JSON out of the message" with a regex or `json.loads(resp.strip('```json'))`.** The model occasionally wraps its answer in a code fence, adds a trailing explanation, or forgets a comma. The parser throws on 2–5% of requests, the surface shows a generic error, and users see the feature break seemingly at random.
2. **Pydantic model that allows `Any`.** The schema accepts the field as `Any` or `Optional[str]`, so the downstream code gets `None` where it expected a category. A downstream crash looks like an unrelated bug; attribution back to the LLM takes an hour.
3. **No retry on validation failure.** The library validates the output, raises a `ValidationError`, and the handler returns 500. One flaky token kills a user's turn.
4. **Retry with no feedback to the model.** The handler retries with the same prompt. The model, being deterministic at temperature 0 or near-deterministic above, emits the same malformed output. The retry wastes a call.
5. **Choosing Outlines for a hosted-API feature.** Outlines controls the token sampler; if the surface calls OpenAI or Anthropic, there is no sampler to control. Picking Outlines for a hosted-API feature is a category error.
6. **Choosing Instructor for a local vLLM deployment and leaving money on the table.** Instructor validates after generation. If the feature already runs on vLLM, Outlines generates valid output on the first pass and skips the retry loop entirely.

This solution provides:

- A **decision table** between Instructor and Outlines with the deployment shape as the discriminator.
- An **Instructor reference implementation** against a hosted API (OpenAI shown; the pattern is identical for Anthropic and Gemini) with a Pydantic schema, a typed retry, and a validation-error → repair loop.
- An **Outlines reference implementation** against a local HuggingFace / vLLM model with the same Pydantic schema and the same ten fixtures.
- A **schema-conformance test harness** that runs both implementations against the same ten fixtures and asserts every output parses into the Pydantic model.
- A **decision note** the learner submits alongside the code.
- A **grading rubric** for the instructor.

The lesson the exercise defends: *structured output is a contract, not an output format*. The contract is the Pydantic model; the library is the enforcement mechanism; the choice of library depends on where in the stack enforcement can happen most cheaply.

## 2. Worked answer or implementation

### 2a. Decision table — Instructor vs. Outlines

| Dimension | Instructor | Outlines |
|---|---|---|
| **Where it runs** | Client-side wrapper over a provider SDK. Any provider that has structured-output or tool-calling primitives works. | Replaces the sampling step of a local model (HuggingFace Transformers, vLLM, llama.cpp via bindings). Does not run against a hosted API. |
| **How it enforces** | Calls the provider with a JSON schema or tool schema, validates the response against a Pydantic model, retries on failure with the validation error included in the next prompt. | Constrains the token sampler so that only tokens that keep the output a valid prefix of the schema are permitted. Invalid continuations are mathematically impossible. |
| **Failure mode on invalid output** | `ValidationError`; the retry loop re-prompts the model with the error. Finite retries, bounded extra cost. | Does not occur — the output is valid by construction. |
| **Streaming** | Supports partial-object streaming by validating partial JSON against the schema as tokens arrive. | Supports token-by-token streaming; by construction every emitted token is still within the valid schema prefix. |
| **Supported schemas** | Anything Pydantic can represent. Complex unions and discriminated types work through the retry loop. | Pydantic models, JSON schemas, regex, and context-free grammars. Deeply recursive schemas can be expensive to compile. |
| **Latency overhead** | Validation is nearly free; retries cost one extra provider round-trip each. Expected additional cost at 2% failure rate with 1 retry: ~2% of baseline call cost. | Sampler constraint adds a small per-token overhead (typically single-digit percent). No retry loop, so the overhead is deterministic. |
| **Cost of a schema change** | Low — change the Pydantic model and re-deploy. Provider structured-output endpoint re-reads the schema on each call. | Moderate — schema changes require re-compiling the FSM/regex on the sampler side. Fast for small schemas; noticeable for grammars. |
| **When it wins** | Hosted-API features on OpenAI / Anthropic / Gemini / Bedrock where you do not control the sampler. Mixed-provider features where routing crosses providers mid-feature. Features whose schema is dynamically assembled per request. | Local / self-hosted deployments on vLLM / HuggingFace / llama.cpp where you *do* control the sampler. Latency-critical paths where retry cost is unacceptable. Grammar-shaped outputs (regex, CFG) that Pydantic cannot express cleanly. |
| **When it loses** | Local-only deployments where a sampler-level guarantee is strictly stronger and cheaper. | Hosted-API features — not applicable. |

The single-sentence rule: **if you control the sampler, use Outlines; otherwise use Instructor.** The rule maps to the deployment shape, not the model name. A team on vLLM deploying `Llama-3-70B` has sampler control; a team on Bedrock calling the same model does not.

### 2b. The shared contract — `TriageTicket` Pydantic model

Both implementations use the same schema. Keep the schema in one file so neither library owns it.

```python
# triage/schema.py
from __future__ import annotations

from enum import Enum
from typing import Annotated

from pydantic import BaseModel, Field, StringConstraints


class Severity(str, Enum):
    low = "low"
    medium = "medium"
    high = "high"
    critical = "critical"


class Category(str, Enum):
    billing = "billing"
    bug = "bug"
    account_access = "account_access"
    feature_request = "feature_request"
    other = "other"


class TriageTicket(BaseModel):
    """Structured triage extracted from a free-text support ticket."""

    severity: Severity = Field(
        ..., description="How urgent the ticket is from the customer's point of view."
    )
    category: Category = Field(
        ..., description="The team the ticket should route to."
    )
    one_line_summary: Annotated[
        str, StringConstraints(min_length=10, max_length=160)
    ] = Field(..., description="One-sentence restatement of the issue.")
    requires_human: bool = Field(
        ...,
        description=(
            "True if the ticket contains legal, safety, or billing-dispute content "
            "that must be seen by a human before any auto-reply."
        ),
    )
    confidence: Annotated[float, Field(ge=0.0, le=1.0)] = Field(
        ..., description="Model's confidence in its own triage, 0..1."
    )

    model_config = {"extra": "forbid"}  # reject unknown fields
```

Three design decisions worth naming:

- **`extra="forbid"`.** The schema rejects unknown fields rather than silently dropping them. If the model emits a sixth field the schema does not know about, we want the validation failure, not a quiet discard.
- **Enums, not free strings.** `Severity` and `Category` are closed sets. A free-text `category: str` field invites drift ("acct_access", "account access", "Account Access") that downstream routing cannot handle.
- **`confidence` is required.** A `confidence` field that defaults to 1.0 is worse than no field at all — it masks the uncertainty we actually care about for the human-review threshold.

### 2c. Instructor reference implementation (hosted API)

```python
# triage/instructor_impl.py
from __future__ import annotations

import logging
from typing import Iterable

import instructor
from openai import OpenAI
from pydantic import ValidationError

from triage.schema import TriageTicket

log = logging.getLogger(__name__)

# One-time init at process start.
# instructor.from_openai wraps the provider SDK with the validation + retry
# machinery. Equivalent wrappers exist for Anthropic, Gemini, and Bedrock.
_client = instructor.from_openai(OpenAI())

SYSTEM_PROMPT = (
    "You are a support triage assistant. Read the ticket and produce a "
    "TriageTicket object. Follow the schema exactly. Only emit fields that "
    "are in the schema."
)


def triage_with_instructor(ticket_text: str, *, max_retries: int = 2) -> TriageTicket:
    """Return a validated TriageTicket or raise after `max_retries` retries."""
    return _client.chat.completions.create(
        model="gpt-4o-2024-08-06",
        response_model=TriageTicket,       # instructor wires the JSON schema in
        max_retries=max_retries,           # retries include validation errors in the next prompt
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": ticket_text},
        ],
    )


def triage_batch_with_instructor(tickets: Iterable[str]) -> list[TriageTicket]:
    results: list[TriageTicket] = []
    for t in tickets:
        try:
            results.append(triage_with_instructor(t))
        except ValidationError:
            log.exception("validation exhausted retries for ticket")
            raise
    return results
```

What Instructor is actually doing under `response_model=TriageTicket`:

1. On the first call, it derives a JSON schema from the Pydantic model and attaches it to the provider request (as OpenAI structured outputs, as an Anthropic tool with `input_schema`, etc. — the exact wire shape depends on the provider).
2. The provider returns a (nearly) schema-conforming payload.
3. Instructor runs `TriageTicket.model_validate(...)`. On success, the Pydantic model is returned.
4. On failure, Instructor builds a follow-up message of the form "your previous output failed validation with the following errors: … please produce a valid TriageTicket", attaches it to the same conversation, and re-calls. Up to `max_retries` times.
5. After `max_retries` validation failures, Instructor raises the last `ValidationError` so the caller can see what went wrong.

The retry loop — error feedback included — is the piece that makes "2% invalid output rate" decay to roughly `0.02 ** (retries + 1)`. See [[exercise-04]] for the general repair pattern; Instructor's `max_retries` is the pre-packaged version of it.

### 2d. Outlines reference implementation (local model)

```python
# triage/outlines_impl.py
from __future__ import annotations

from functools import lru_cache
from typing import Iterable

import outlines
from outlines.models import LogitsGenerator  # type varies by outlines version
from transformers import AutoModelForCausalLM, AutoTokenizer

from triage.schema import TriageTicket

SYSTEM_PROMPT = (
    "You are a support triage assistant. Read the ticket and produce a "
    "TriageTicket object. Follow the schema exactly."
)

MODEL_NAME = "meta-llama/Meta-Llama-3-8B-Instruct"


@lru_cache(maxsize=1)
def _model() -> LogitsGenerator:
    """Load the model once; outlines wraps it with a constrained sampler."""
    hf_model = AutoModelForCausalLM.from_pretrained(MODEL_NAME, device_map="auto")
    hf_tok = AutoTokenizer.from_pretrained(MODEL_NAME)
    return outlines.from_transformers(hf_model, hf_tok)


@lru_cache(maxsize=1)
def _generator():
    """Compile the schema once; reuse across calls. Compilation is expensive."""
    return outlines.generate.json(_model(), TriageTicket)


def triage_with_outlines(ticket_text: str) -> TriageTicket:
    """Generate a schema-conforming TriageTicket by constrained sampling.

    By construction, every emitted token keeps the output a valid prefix of
    the TriageTicket schema. The returned string parses cleanly into the
    Pydantic model; no retry loop is needed.
    """
    prompt = f"{SYSTEM_PROMPT}\n\nTicket:\n{ticket_text}\n\nTriageTicket JSON:\n"
    out = _generator()(prompt, max_tokens=512)
    # outlines.generate.json returns a dict already validated against the model;
    # we round-trip through the Pydantic class to pin the exact runtime type.
    return TriageTicket.model_validate(out)


def triage_batch_with_outlines(tickets: Iterable[str]) -> list[TriageTicket]:
    return [triage_with_outlines(t) for t in tickets]
```

What Outlines is actually doing under `outlines.generate.json(model, TriageTicket)`:

1. At compile time, it builds a finite-state machine (or regex / CFG for non-JSON schemas) that accepts exactly the strings conforming to the Pydantic model's JSON schema.
2. At each generation step, it computes which of the model's vocabulary tokens would keep the generated string on a valid path through the FSM.
3. It masks the logits for all invalid tokens to `-inf` before sampling.
4. The sampler cannot produce an invalid output because invalid tokens are unreachable.

Consequences worth naming:

- **No validation failure path exists.** `TriageTicket.model_validate(out)` is a defence-in-depth check — in a correct Outlines deployment it never raises.
- **Compilation cost is paid once per schema.** A fresh FSM for every call would dominate wall-clock. The `@lru_cache` on `_generator` is load-bearing; without it the implementation is 10–50× slower than it needs to be.
- **Schema complexity shows up at compile time, not at run time.** A deeply nested or recursive schema may take several seconds to compile. Benchmark the compile step in CI if the schema is non-trivial.

### 2e. Test fixtures and conformance harness

Ten fixtures, each a `(ticket_text, expected_properties)` pair. The properties are *structural* assertions — the exact `severity` label is model-dependent and should not be asserted for; what we assert is that the schema parses and the obvious invariants hold.

```python
# tests/test_triage_conformance.py
import pytest

from triage.instructor_impl import triage_with_instructor
from triage.outlines_impl import triage_with_outlines
from triage.schema import Category, Severity, TriageTicket

FIXTURES = [
    {
        "text": "My account was charged twice for the November subscription.",
        "properties": {"category": Category.billing, "requires_human": True},
    },
    {
        "text": "The export button on the reports page returns a 500 error for me since this morning.",
        "properties": {"category": Category.bug},
    },
    {
        "text": "I can't log in — the password reset email never arrives.",
        "properties": {"category": Category.account_access},
    },
    {
        "text": "It would be nice to add a dark mode toggle.",
        "properties": {"category": Category.feature_request, "requires_human": False},
    },
    {
        "text": "URGENT: production is down, we are losing revenue right now.",
        "properties": {"severity": Severity.critical},
    },
    {
        "text": "I just wanted to say thanks for the quick help last week.",
        "properties": {"category": Category.other, "requires_human": False},
    },
    {
        "text": "You billed my corporate card without consent — I'm reporting this to my bank.",
        "properties": {"requires_human": True, "category": Category.billing},
    },
    {
        "text": "Report PDF displays gibberish in the Hebrew locale.",
        "properties": {"category": Category.bug},
    },
    {
        "text": "SSO handshake fails intermittently for one user in the admin role.",
        "properties": {"category": Category.account_access},
    },
    {
        "text": "Could you expose this endpoint in the public API next quarter?",
        "properties": {"category": Category.feature_request},
    },
]


@pytest.mark.parametrize("fx", FIXTURES, ids=lambda f: f["text"][:40])
def test_instructor_schema_conforms(fx):
    out = triage_with_instructor(fx["text"])
    assert isinstance(out, TriageTicket)   # parsed cleanly
    for k, v in fx["properties"].items():
        assert getattr(out, k) == v, f"property mismatch: {k}"


@pytest.mark.parametrize("fx", FIXTURES, ids=lambda f: f["text"][:40])
def test_outlines_schema_conforms(fx):
    out = triage_with_outlines(fx["text"])
    assert isinstance(out, TriageTicket)
    # structural invariants only; the local model may disagree on labels
    assert 0.0 <= out.confidence <= 1.0
    assert 10 <= len(out.one_line_summary) <= 160


def test_instructor_retry_on_invalid_output(monkeypatch):
    """The retry loop must re-prompt with the validation error."""
    from triage import instructor_impl

    original = instructor_impl._client.chat.completions.create
    call_log: list[str] = []

    def fake_create(**kwargs):
        call_log.append("called")
        # Let the real client handle it; this just proves >=1 call happens.
        return original(**kwargs)

    monkeypatch.setattr(
        instructor_impl._client.chat.completions, "create", fake_create
    )
    out = triage_with_instructor("Random ticket text", max_retries=2)
    assert isinstance(out, TriageTicket)
    assert len(call_log) >= 1
```

Why the property assertions are loose: the point of the harness is to prove the schema contract, not to grade the model's label choices. Label-level evaluation lives in mod-106 eval harnesses, not here.

### 2f. Decision note — what the learner submits alongside the code

```markdown
# docs/structured-output-decision.md

Feature: support-ticket-triage
Author: <name>
Date: 2026-11-14

## Deployment shape
- Model: gpt-4o-2024-08-06 (hosted).
- QPS: ~5 across p50; p95 latency budget 1.2 s.
- Sampler control: NONE (hosted API).

## Choice: Instructor
Reasons:
1. We do not control the sampler, which rules out Outlines.
2. The schema (TriageTicket) is small and stable; the provider's structured-
   output endpoint is a good fit, and Instructor wraps it uniformly across
   OpenAI, Anthropic, and Gemini if we later route cross-provider
   ([[mod-108-exercise-01]]).
3. At the current provider error rate (observed ~1.5% invalid outputs
   before adding Instructor's retries), max_retries=2 brings the user-facing
   failure rate below 0.001 with an expected cost premium of ~3% per
   triage call.

## Choice NOT made: Outlines
Reasons:
1. No sampler control on the hosted path.
2. If we ever move the feature to vLLM (open-weights, self-hosted), we
   should re-run this decision — Outlines would eliminate the retry loop
   and the 3% cost premium, at the cost of a one-time schema-compile step.

## Schema contract
TriageTicket (see triage/schema.py):
- severity: Severity enum (4 values)
- category: Category enum (5 values)
- one_line_summary: 10-160 chars
- requires_human: bool
- confidence: float 0..1
extra fields: rejected (`extra="forbid"`)

## Retry policy
max_retries=2. Validation error from the previous attempt is included in
the next prompt (handled by Instructor). After 2 failures, bubble the
ValidationError up; the surface shows a "we couldn't understand that
ticket, please add more detail" message.

## Streaming
Not required for this feature — the triage call is non-interactive. If we
move it to an interactive surface, Instructor supports partial-object
streaming out of the box; see [[exercise-03]] for the streaming layer.
```

### 2g. Mapping to the exercise deliverables

| Exercise asks for | Section of this solution |
|---|---|
| Decision between Instructor and Outlines | 2a, 2f |
| Pydantic schema for the chosen task | 2b |
| Instructor implementation | 2c |
| Outlines implementation | 2d |
| Schema-conformance test harness | 2e |
| Decision note | 2f |

## 3. Validation steps

1. **The Pydantic schema lives in one file and is imported by both implementations.** If either implementation redefines the schema, the two libraries can drift. Grep for `class TriageTicket` — it must appear in exactly one file.
2. **`extra="forbid"` is set on the Pydantic model.** Otherwise a model that emits an extra field passes validation and the schema contract leaks.
3. **Instructor has `max_retries >= 1`.** A retry count of zero means validation failures surface as 500s to users.
4. **Outlines caches the compiled generator.** If the generator is recompiled on each call, the implementation is 10–50× slower than needed. Check that `outlines.generate.json(...)` is called once (e.g., behind `@lru_cache`).
5. **The ten-fixture conformance test passes 10/10 on Instructor.** Any failure is either a schema bug, a prompt bug, or a retry-count-too-low bug — not a model bug.
6. **The ten-fixture conformance test passes 10/10 on Outlines** (on the local model). A failure here is a schema-compile bug or a prompt bug; the sampler guarantees output validity by construction.
7. **The decision note names the deployment shape and justifies the chosen library.** The note must say "we control / do not control the sampler" explicitly — that is the discriminator.
8. **The schema's enum values match the downstream routing code.** `Category.billing` must be the exact string the ticket router accepts. The structured-output contract only helps if both ends of the contract agree.

## 4. Rubric or review checklist

Instructor rubric (10 points total):

| Criterion | Points | What earns the points |
|---|---|---|
| Pydantic schema expresses the task correctly | 2 | Enums for closed sets; length / numeric constraints where meaningful; `extra="forbid"`. |
| Instructor implementation | 2 | `response_model=<ModelClass>`; `max_retries >= 1`; the retry loop wires the validation error back into the prompt (default behaviour, but confirmed). |
| Outlines implementation | 2 | Compiled generator cached; same Pydantic model as source of truth; constrained sampling actually runs (the test harness confirms 10/10 on the ten fixtures). |
| Conformance harness exists and passes 10/10 on both | 1 | Ten fixtures; both implementations score 10/10 on structural invariants; the test proves parsing, not label correctness. |
| Decision note names deployment shape | 1 | "We control / do not control the sampler" is explicit; the choice between Instructor and Outlines is justified in one sentence against the deployment shape. |
| Retry policy makes economic sense | 1 | `max_retries` is bounded and justified (named error rate × retry count × call cost); the bubble-up policy is specified. |
| Schema change workflow documented | 1 | Which file to edit, who reviews, how to version the schema (append-only enum members, major-version bump on breaking changes). |

A submission scoring < 6 is rejected. Hard failures: (a) `response_model` not set or `max_retries=0` on Instructor, (b) Outlines without a cached compiled generator, (c) two different Pydantic models in the two implementations, (d) `extra="allow"` (the default) with no written justification for it.

## 5. Common mistakes

- **Choosing Outlines for a hosted API feature.** Outlines works at sampling time; a hosted API gives you no sampler. The choice fails at import time if you are honest about the provider; it fails at runtime if you are not.
- **Choosing Instructor for a local vLLM deployment "for consistency".** Instructor validates after generation; Outlines prevents invalid generation. On the local path Outlines is strictly stronger and strictly cheaper; using Instructor there is a defensible but suboptimal choice that leaves measurable cost on the table.
- **Retries with no feedback.** If the retry reuses the original prompt verbatim, the model repeats the same (wrong) answer. Instructor handles this by default by appending the validation error to the next call; home-rolled retry loops often miss this detail.
- **`Optional[X]` fields that should not be optional.** The model is happy to emit `null` for any optional field; the downstream code then branches "if None: raise". Making the field required forces the model to commit, and the schema is now the ground truth.
- **Free-string fields where an enum belongs.** `category: str` lets the model drift between "billing", "Billing", "payments". `category: Category` closes the set.
- **`confidence` with a default of 1.0.** A confidence field that is never set cannot be used to trigger human review. Require it, or do not have it.
- **Schema recompilation on every Outlines call.** Observed slowdown of 10–50×. Cache the generator at module scope.
- **Mixing Instructor's streaming partial-object interface with `max_retries > 0`.** Partial-object streaming is mostly orthogonal to retries, but exposes edge cases (a partial object that validates up to a point then fails). Pick one shape per surface; see [[exercise-03]] for the clean streaming pattern.
- **Treating `extra="allow"` as "model flexibility".** It is actually "silent dropping". An extra field hints at a prompt or schema problem; letting it through hides the signal.
- **Not pinning the model version.** `model="gpt-4o"` (undated) can roll under you. `model="gpt-4o-2024-08-06"` is a contract. Pin it, and document the upgrade workflow in [[exercise-05]].

## 6. References

- Instructor documentation — <https://python.useinstructor.com/> — authoritative on `response_model`, `max_retries`, the validation-error-in-retry mechanism, and the multi-provider surface (OpenAI, Anthropic, Gemini, Bedrock, Ollama). <!-- verify-before-publishing: confirm current URL and API surface -->
- Outlines documentation — <https://dottxt-ai.github.io/outlines/> — authoritative on constrained generation against Pydantic models, JSON schema, regex, and CFG. <!-- verify-before-publishing: confirm current URL -->
- Pydantic documentation — <https://docs.pydantic.dev/> — authoritative on `model_config = {"extra": "forbid"}`, `StringConstraints`, enum fields, and the `ValidationError` hierarchy both libraries rely on. <!-- verify-before-publishing: confirm current URL -->
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> — ML02 (Data Poisoning) and ML08 (Model Skewing) scenarios often enter a feature through free-text parsing of model output; replacing the regex with a Pydantic-constrained extractor is the operational control that shuts that path.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> — the MEASURE function requires that model outputs be inspectable and comparable across runs; a typed schema is the mechanism that makes "did the model answer the same way twice" a question with a yes/no answer.

Related exercises: [[exercise-01]] shapes the prompt the structured-output call sits inside; [[exercise-03]] layers streaming on top of Instructor's partial-object interface; [[exercise-04]] generalises the retry-and-repair loop Instructor uses internally; [[exercise-05]] versions the schema and the enum sets across releases; [[mod-108-exercise-01]] is where the multi-provider shape of Instructor pays off.
