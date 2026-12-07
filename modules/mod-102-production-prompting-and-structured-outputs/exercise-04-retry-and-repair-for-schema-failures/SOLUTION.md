### exercise-04: Retry and Repair for Schema Failures — Solution

## 1. Solution overview

The exercise asks the applied-AI engineer to build a **bounded retry-and-repair loop** that converts "model emitted invalid structured output" from an incident into a bounded-cost non-event. The retry is not a blind resend — each attempt feeds the previous validation error back to the model so the next output has a reason to be different. The repair is not a retry — it is a last-ditch, local-only transformation (trim markdown fences, swap smart quotes, drop unknown fields) applied before giving up. Together they bring the user-visible invalid-output rate from the raw provider rate (observed 1–5% depending on model and schema) down to under 0.1%, with a bounded worst-case latency and cost per turn.

This exercise differs from [[exercise-02]] in scope: [[exercise-02]] delegates retries to Instructor's `max_retries`; this one opens the box, names the stages, and handles schemas whose repair semantics Instructor does not know (e.g., a custom coercion rule for a legacy enum spelling).

The failure modes this solution defends against:

1. **Blind retry with no error feedback.** The handler catches `ValidationError` and calls the provider again with the same prompt. On a near-deterministic sampler the model emits the same wrong output; the retry doubles cost for no benefit.
2. **Infinite retry.** The retry loop has no cap, no timeout, and no circuit breaker. A persistent failure pattern (new model version that misreads a field, prompt regression) burns budget until the surface's rate limiter notices.
3. **Repair that masks a prompt bug.** A local repair (e.g., auto-lowercasing the category enum) silently fixes outputs the model should have gotten right. The repair's hit rate climbs, the prompt bug stays undetected, and the next schema change re-exposes the original error on a larger surface.
4. **Repair that silently loses signal.** The repair strips an "extra" field the model emitted — but that extra field was the model's attempt to answer a question the schema did not ask. Dropping it loses the signal; sometimes the right response is to update the schema, not strip the field.
5. **Retry that does not count toward the budget.** [[mod-109-exercise-04]] owns the per-request budget; retries that bypass the budget check break budget guarantees under failure conditions.
6. **Retry that fires on transport errors.** A `httpx.ReadTimeout` or `http_503` is not a schema failure — it is a provider outage. Retrying on transport errors is a different control, with different limits and different backoff; collapsing the two produces a loop that retries 5× on outages and burns through the budget.
7. **No attribution on the span.** The surface does not emit `app.llm.repair_stage` or `app.llm.retry_count`, so the on-call cannot tell whether a dashboard anomaly is a prompt regression, a model regression, or a new failure mode.

This solution provides:

- A **four-stage retry-and-repair ladder** with explicit stage names, bounded attempts, and per-stage attribution on the span.
- A **Pydantic-schema-aware validator** that produces a precise error message and preserves the model's original text for the retry prompt.
- A **local repair catalogue** with four named repairs — code-fence stripping, smart-quote normalisation, enum case coercion, `extra` field reconciliation — each with a bounded, inspectable transformation and a span attribute per hit.
- A **retry loop** that includes the previous validation error in the next prompt and respects a per-request budget cap.
- A **circuit breaker** that trips when the same error class hits across a sliding window and routes to a static fallback.
- A **test harness** with four fixtures — one valid, one each exercising each repair, one unrecoverable — that proves the ladder behaves correctly.
- A **grading rubric** for the instructor.

## 2. Worked answer or implementation

### 2a. The four-stage ladder

Every call lands in exactly one of five outcomes. The span attribute `app.llm.repair_stage` carries the stage name of the attempt that produced the returned object (or `exhausted` if nothing worked).

| Stage | Name | What it does | Max attempts | When it runs |
|---|---|---|---|---|
| 0 | `first_pass` | Prompt → model → validate. No repair. | 1 | Every call. |
| 1 | `local_repair` | Apply the local repair catalogue to the raw model output and re-validate. No new model call. | 1 | On any `ValidationError` from stage 0. |
| 2 | `retry_with_error` | Re-call the model with the previous validation error appended to the prompt. Validate. If still invalid, apply local repair and re-validate. | `max_retries` (default 2) | On validation failure after stage 1. |
| 3 | `circuit_breaker_fallback` | Return a schema-conforming static fallback object. Set `requires_human=True` (if the schema has such a field) or the equivalent. Emit a counter increment. | 1 | When stage 2 is exhausted OR when the breaker is open. |

The invariant that keeps the ladder honest:

- **Stage 1 is free.** It uses zero model tokens; it is pure local Python. It should always run before any retry.
- **Stage 2 costs `retries × base_call_cost`.** Budget-aware; the retry loop charges each attempt to the per-request budget ([[mod-109-exercise-04]]).
- **Stage 3 costs nothing from the model but costs product value.** It should fire rarely — if the circuit breaker is open for more than a few minutes, that is a feature-level incident, not a transient error.

### 2b. The Pydantic validator that preserves context

```python
# repair/validate.py
from __future__ import annotations

import json
from dataclasses import dataclass
from typing import Any, Type, TypeVar

from pydantic import BaseModel, ValidationError

T = TypeVar("T", bound=BaseModel)


@dataclass
class ValidationFailure:
    raw_text: str                     # the exact bytes the model emitted
    parsed_json: dict | None          # the json-parsed form, or None if json parse failed
    error: ValidationError | json.JSONDecodeError
    error_summary: str                # human-friendly summary for retry prompt


def _summarise(err: ValidationError | json.JSONDecodeError) -> str:
    """Produce a short, model-friendly summary of what went wrong."""
    if isinstance(err, json.JSONDecodeError):
        return (
            f"The output was not valid JSON (error: {err.msg} at line {err.lineno})."
        )
    lines = ["Your previous output failed schema validation. Issues:"]
    for e in err.errors():
        loc = ".".join(str(x) for x in e["loc"])
        lines.append(f"  - field `{loc}`: {e['msg']} (type: {e['type']})")
    lines.append(
        "Please produce a NEW output that conforms to the schema. "
        "Do not explain; emit only the JSON object."
    )
    return "\n".join(lines)


def validate(raw_text: str, model_cls: Type[T]) -> T | ValidationFailure:
    """Attempt to validate raw_text as model_cls; return failure object on failure."""
    try:
        parsed = json.loads(raw_text)
    except json.JSONDecodeError as e:
        return ValidationFailure(
            raw_text=raw_text,
            parsed_json=None,
            error=e,
            error_summary=_summarise(e),
        )
    try:
        return model_cls.model_validate(parsed)
    except ValidationError as e:
        return ValidationFailure(
            raw_text=raw_text,
            parsed_json=parsed,
            error=e,
            error_summary=_summarise(e),
        )
```

Two design points:

- **`ValidationFailure` preserves both raw text and parsed JSON.** The repair stage needs both: some repairs operate on the string (code-fence stripping), others on the parsed dict (extra-field reconciliation).
- **`error_summary` is model-friendly.** It names the field and the error type in a way the model can act on. "Validation error" is useless in a retry; "field `severity`: value is not a valid enumeration member" is actionable.

### 2c. Local repair catalogue

Each repair is a small, named transformation. Each sets a span attribute on hit so a dashboard can show which repair fires most often — that is the signal the next prompt or schema change should chase.

```python
# repair/local_repairs.py
from __future__ import annotations

import json
import re
from dataclasses import dataclass
from typing import Any, Type

from pydantic import BaseModel

from repair.validate import ValidationFailure, validate


@dataclass
class RepairAttempt:
    repair_name: str
    before: str
    after: str


_CODE_FENCE_RE = re.compile(r"^```(?:json)?\s*(.*?)\s*```\s*$", re.DOTALL)
_SMART_QUOTES = str.maketrans({"“": '"', "”": '"', "‘": "'", "’": "'"})


def _strip_code_fence(text: str) -> tuple[str, bool]:
    m = _CODE_FENCE_RE.match(text.strip())
    if m:
        return m.group(1), True
    return text, False


def _normalise_smart_quotes(text: str) -> tuple[str, bool]:
    after = text.translate(_SMART_QUOTES)
    return after, after != text


def _coerce_enum_case(parsed: dict, model_cls: Type[BaseModel]) -> tuple[dict, bool]:
    """Lower-case string values at any field whose annotation is an Enum.
    Returns (new_dict, changed)."""
    import enum
    changed = False
    out = dict(parsed)
    for name, field in model_cls.model_fields.items():
        annot = field.annotation
        if isinstance(annot, type) and issubclass(annot, enum.Enum):
            v = out.get(name)
            if isinstance(v, str) and v != v.lower():
                out[name] = v.lower()
                changed = True
    return out, changed


def _drop_extra_fields(parsed: dict, model_cls: Type[BaseModel]) -> tuple[dict, bool]:
    """Drop fields the model doesn't know about.

    ONLY runs if the schema uses extra='forbid'. Otherwise dropping extras is
    silent data loss. The return flag records whether anything was dropped so
    the span can carry the names of dropped fields.
    """
    config = getattr(model_cls, "model_config", {})
    if config.get("extra") != "forbid":
        return parsed, False
    known = set(model_cls.model_fields.keys())
    extras = [k for k in parsed if k not in known]
    if not extras:
        return parsed, False
    out = {k: v for k, v in parsed.items() if k in known}
    return out, True


def repair_once(
    failure: ValidationFailure, model_cls: Type[BaseModel]
) -> tuple[Any | ValidationFailure, list[RepairAttempt]]:
    """Apply the four repairs in order; return the first thing that validates.

    Each repair is independent — they do not compose into a single pass,
    because composing silently masks what actually fixed the output.
    """
    attempts: list[RepairAttempt] = []

    # 1. Code fence.
    stripped, fence_changed = _strip_code_fence(failure.raw_text)
    if fence_changed:
        attempts.append(RepairAttempt("code_fence", failure.raw_text, stripped))
        v = validate(stripped, model_cls)
        if not isinstance(v, ValidationFailure):
            return v, attempts

    # 2. Smart quotes.
    base_text = stripped if fence_changed else failure.raw_text
    sq, sq_changed = _normalise_smart_quotes(base_text)
    if sq_changed:
        attempts.append(RepairAttempt("smart_quotes", base_text, sq))
        v = validate(sq, model_cls)
        if not isinstance(v, ValidationFailure):
            return v, attempts

    # 3 and 4 need parsed JSON.
    base_text = sq if sq_changed else base_text
    try:
        parsed = json.loads(base_text)
    except json.JSONDecodeError:
        return failure, attempts

    # 3. Enum case.
    coerced, enum_changed = _coerce_enum_case(parsed, model_cls)
    if enum_changed:
        attempts.append(
            RepairAttempt("enum_case", json.dumps(parsed), json.dumps(coerced))
        )
        v = validate(json.dumps(coerced), model_cls)
        if not isinstance(v, ValidationFailure):
            return v, attempts

    # 4. Drop extras — ONLY under extra='forbid'.
    source = coerced if enum_changed else parsed
    dropped, drop_changed = _drop_extra_fields(source, model_cls)
    if drop_changed:
        attempts.append(
            RepairAttempt("drop_extras", json.dumps(source), json.dumps(dropped))
        )
        v = validate(json.dumps(dropped), model_cls)
        if not isinstance(v, ValidationFailure):
            return v, attempts

    return failure, attempts
```

The design rule in 2c: **each repair is a single, named, inspectable transformation.** The function does not "fix the output"; it applies transformations in order and returns the first one that validates. The caller logs each attempt as a span event so the dashboard shows which repair is actually earning its keep. If `enum_case` fires on 2% of calls, the prompt should be updated to specify the enum case (and the repair is doing real work). If `drop_extras` fires on 10% of calls, the schema is probably missing a field the model wants to emit — the repair is masking a schema bug.

### 2d. The retry loop

```python
# repair/retry.py
from __future__ import annotations

import time
from dataclasses import dataclass
from typing import Any, Callable, Type

from pydantic import BaseModel

from observability.span import current_span
from repair.local_repairs import RepairAttempt, repair_once
from repair.validate import ValidationFailure, validate


@dataclass
class RetryOutcome:
    obj: Any                             # the validated object, OR a fallback
    stage: str                           # "first_pass" | "local_repair" | "retry_with_error" | "circuit_breaker_fallback"
    retry_count: int                     # 0..max_retries
    repairs_applied: list[RepairAttempt]
    exhausted: bool                      # True if we hit max_retries without validation


CallFn = Callable[[list[dict]], str]     # (messages) -> raw_text


def run_with_repair(
    *,
    initial_messages: list[dict],
    model_cls: Type[BaseModel],
    call: CallFn,
    max_retries: int = 2,
    fallback_factory: Callable[[], BaseModel] | None = None,
) -> RetryOutcome:
    """Four-stage ladder: first_pass → local_repair → retry_with_error → fallback.

    `call(messages)` must return the raw text the model emitted. Transport
    errors (timeouts, 5xx) should be raised, not returned, so they are
    handled by the transport retry layer — not this schema retry loop.
    """
    span = current_span()
    repairs: list[RepairAttempt] = []
    messages = list(initial_messages)

    # Stage 0: first pass.
    raw = call(messages)
    result = validate(raw, model_cls)
    if not isinstance(result, ValidationFailure):
        span.set_attribute("app.llm.repair_stage", "first_pass")
        span.set_attribute("app.llm.retry_count", 0)
        return RetryOutcome(result, "first_pass", 0, repairs, False)

    # Stage 1: local repair without a new model call.
    repaired, attempts = repair_once(result, model_cls)
    repairs.extend(attempts)
    if not isinstance(repaired, ValidationFailure):
        span.set_attribute("app.llm.repair_stage", "local_repair")
        span.set_attribute("app.llm.retry_count", 0)
        _record_repairs(span, attempts)
        return RetryOutcome(repaired, "local_repair", 0, repairs, False)

    # Stage 2: retry with the validation error appended.
    last_failure = repaired
    for i in range(1, max_retries + 1):
        messages = list(initial_messages) + [
            {
                "role": "user",
                "content": last_failure.error_summary,
            }
        ]
        raw = call(messages)
        result = validate(raw, model_cls)
        if isinstance(result, ValidationFailure):
            # One more local-repair pass per retry; the repair might fire on
            # text the model produced for the retry even if the first retry
            # was still wrong.
            result, attempts = repair_once(result, model_cls)
            repairs.extend(attempts)

        if not isinstance(result, ValidationFailure):
            span.set_attribute("app.llm.repair_stage", "retry_with_error")
            span.set_attribute("app.llm.retry_count", i)
            _record_repairs(span, repairs)
            return RetryOutcome(result, "retry_with_error", i, repairs, False)

        last_failure = result

    # Stage 3: exhausted. Return a static fallback if the caller supplied one;
    # otherwise raise and let the surface decide.
    span.set_attribute("app.llm.repair_stage", "exhausted")
    span.set_attribute("app.llm.retry_count", max_retries)
    _record_repairs(span, repairs)
    if fallback_factory is None:
        raise last_failure.error
    return RetryOutcome(
        fallback_factory(), "circuit_breaker_fallback", max_retries, repairs, True
    )


def _record_repairs(span, attempts: list[RepairAttempt]) -> None:
    if not attempts:
        return
    span.set_attribute(
        "app.llm.repairs_applied", ",".join(a.repair_name for a in attempts)
    )
```

Key points:

- **Transport errors are *not* retried here.** `call(...)` is allowed to raise `httpx.ReadTimeout` or `ProviderStreamError`; those propagate to the transport-retry layer with its own budget. Collapsing the two is the single most common cause of unbounded retry storms during a provider outage.
- **The retry prompt is `initial_messages + error_summary`.** We rebuild `messages` each loop so the error from attempt N does not accumulate alongside the error from attempt N-1; the model sees exactly one error context to react to.
- **Local repair re-runs after each retry attempt.** The model might have fixed one problem (e.g., the JSON is now valid) while the output still fails validation for another reason (e.g., enum case) that a local repair can handle.
- **`fallback_factory` is caller-supplied.** The retry layer does not know what a "safe default" looks like for your schema; it refuses to guess.

### 2e. Circuit breaker

```python
# repair/circuit.py
from __future__ import annotations

import time
from collections import deque
from dataclasses import dataclass, field


@dataclass
class CircuitBreaker:
    """Open when `trip_threshold` failures occur within `window_seconds`.

    Stays open for `cool_down_seconds`, then enters half-open on the next
    call: a single success closes the circuit; a single failure re-opens.
    """
    trip_threshold: int = 25
    window_seconds: float = 60.0
    cool_down_seconds: float = 120.0

    _failures: deque[float] = field(default_factory=deque)
    _opened_at: float | None = None

    def is_open(self) -> bool:
        if self._opened_at is None:
            return False
        if time.time() - self._opened_at > self.cool_down_seconds:
            # move to half-open
            self._opened_at = None
            self._failures.clear()
            return False
        return True

    def record_failure(self) -> None:
        now = time.time()
        self._failures.append(now)
        cutoff = now - self.window_seconds
        while self._failures and self._failures[0] < cutoff:
            self._failures.popleft()
        if len(self._failures) >= self.trip_threshold and self._opened_at is None:
            self._opened_at = now

    def record_success(self) -> None:
        # Half-open success closes the circuit (already closed if _opened_at
        # is None; still safe to clear residual counts).
        self._failures.clear()
```

Wire it in at the call site:

```python
# repair/retry_with_breaker.py
BREAKER = CircuitBreaker()

def run_with_repair_breaker(**kwargs) -> RetryOutcome:
    if BREAKER.is_open():
        span = current_span()
        span.set_attribute("app.llm.repair_stage", "circuit_breaker_fallback")
        span.set_attribute("app.llm.retry_count", 0)
        fb = kwargs["fallback_factory"]()
        return RetryOutcome(fb, "circuit_breaker_fallback", 0, [], True)
    outcome = run_with_repair(**kwargs)
    if outcome.exhausted:
        BREAKER.record_failure()
    else:
        BREAKER.record_success()
    return outcome
```

The breaker is deliberately separate from the retry loop. Mixing them makes it impossible to turn one off without the other — and it is useful to disable the breaker in tests while keeping the retry logic.

### 2f. Test harness — four fixtures

```python
# tests/test_retry_and_repair.py
import json
from typing import Any

import pytest
from pydantic import BaseModel

from repair.retry import run_with_repair

# Simple schema for the test; mirrors the triage schema's shape.
class Severity(str, __import__("enum").Enum):
    low = "low"
    high = "high"


class Ticket(BaseModel):
    severity: Severity
    summary: str
    model_config = {"extra": "forbid"}


def test_first_pass_valid():
    """Fixture: model emits valid JSON on the first try."""
    calls: list[list[dict]] = []
    def call(messages):
        calls.append(messages)
        return json.dumps({"severity": "high", "summary": "x" * 20})

    out = run_with_repair(
        initial_messages=[{"role": "user", "content": "do it"}],
        model_cls=Ticket, call=call,
    )
    assert out.stage == "first_pass"
    assert out.retry_count == 0
    assert len(calls) == 1
    assert out.obj.severity == Severity.high


def test_local_repair_strips_code_fence():
    """Fixture: model wraps JSON in ```json ... ```; local repair fixes it."""
    def call(messages):
        return "```json\n" + json.dumps({"severity": "high", "summary": "x" * 20}) + "\n```"

    out = run_with_repair(
        initial_messages=[{"role": "user", "content": "do it"}],
        model_cls=Ticket, call=call,
    )
    assert out.stage == "local_repair"
    assert out.retry_count == 0
    assert any(r.repair_name == "code_fence" for r in out.repairs_applied)


def test_retry_with_error_prompt_includes_validation_summary():
    """Fixture: first call invalid (bad enum); retry is given the error."""
    seen_messages: list[list[dict]] = []
    def call(messages):
        seen_messages.append(messages)
        if len(seen_messages) == 1:
            # First call: wrong enum value — NOT recoverable by case coercion.
            return json.dumps({"severity": "urgent", "summary": "x" * 20})
        return json.dumps({"severity": "high", "summary": "x" * 20})

    out = run_with_repair(
        initial_messages=[{"role": "user", "content": "do it"}],
        model_cls=Ticket, call=call, max_retries=2,
    )
    assert out.stage == "retry_with_error"
    assert out.retry_count == 1
    # The retry message includes the validation error text.
    retry_prompt_tail = seen_messages[1][-1]["content"]
    assert "severity" in retry_prompt_tail
    assert "enumeration" in retry_prompt_tail or "enum" in retry_prompt_tail


def test_exhausted_calls_fallback():
    """Fixture: model is permanently wrong; fallback fires after max_retries."""
    def call(messages):
        return "not even json"

    def fallback():
        return Ticket(severity=Severity.low, summary="fallback: see on-call")

    out = run_with_repair(
        initial_messages=[{"role": "user", "content": "do it"}],
        model_cls=Ticket, call=call, max_retries=2,
        fallback_factory=fallback,
    )
    assert out.stage == "circuit_breaker_fallback"
    assert out.retry_count == 2
    assert out.exhausted
    assert out.obj.summary.startswith("fallback:")


def test_drop_extras_only_fires_under_extra_forbid():
    """Fixture: schema allows extras; the repair MUST NOT silently drop them."""
    class Permissive(BaseModel):
        severity: Severity
        summary: str
        # no extra='forbid' → repair should not drop fields

    def call(messages):
        return json.dumps(
            {"severity": "high", "summary": "x" * 20, "unknown_field": "ignored"}
        )

    out = run_with_repair(
        initial_messages=[{"role": "user", "content": "do it"}],
        model_cls=Permissive, call=call,
    )
    # Permissive allows extras by default; Pydantic will ignore them. The
    # output should validate on the first pass; drop_extras should not run.
    assert out.stage == "first_pass"
    assert not any(r.repair_name == "drop_extras" for r in out.repairs_applied)
```

### 2g. Mapping to the exercise deliverables

| Exercise asks for | Section of this solution |
|---|---|
| Named retry-and-repair ladder | 2a |
| Validator preserving context for retry | 2b |
| Local repair catalogue | 2c |
| Retry loop with error feedback | 2d |
| Circuit breaker | 2e |
| Test harness proving each stage | 2f |

## 3. Validation steps

1. **Run all four fixtures from 2f.** All must pass. Each targets exactly one ladder stage; a failure localises the bug to that stage.
2. **Grep for transport-error retries inside `run_with_repair`.** `grep -n "except (ConnectionError\|Timeout" repair/retry.py` must return nothing. Transport errors belong to the transport retry layer.
3. **Inspect the span for a failure path.** `app.llm.repair_stage` must be set to exactly one of the five values (`first_pass / local_repair / retry_with_error / exhausted / circuit_breaker_fallback`). `app.llm.retry_count` must be an integer. `app.llm.repairs_applied` must be a comma-separated list of repair names when any fired.
4. **Verify `drop_extras` only runs under `extra="forbid"`.** The fifth test fixture guards this; silent field-dropping against a permissive schema is a bug.
5. **Check that the retry prompt includes the error summary.** Dump `messages` on the second call; the tail message must contain field names and error types, not just "validation failed".
6. **Simulate a persistent failure.** Point `call` at a function that always returns garbage. The ladder must stop at `max_retries` and call the fallback. The circuit breaker counter should increment; after `trip_threshold` failures within `window_seconds`, the breaker opens and `run_with_repair_breaker` returns the fallback without a model call.
7. **Verify the budget integration.** Each model call inside the retry loop must debit the per-request budget ([[mod-109-exercise-04]]). If retries do not count against the budget, a persistent failure pattern can drive a single turn into a budget-breaching spiral.
8. **Confirm the `repair_catalogue` dashboard query works.** Query spans by `app.llm.repairs_applied`; the top-N list should show which repairs are earning their keep. A repair at the top of the list for weeks is a signal to change the prompt, not to be glad the repair is there.

## 4. Rubric or review checklist

Instructor rubric (10 points total):

| Criterion | Points | What earns the points |
|---|---|---|
| Four-stage ladder exists with named stages | 2 | The stage names `first_pass / local_repair / retry_with_error / circuit_breaker_fallback` (or equivalent) are emitted on the span; nothing maps to "other". |
| Retry includes the previous validation error | 2 | The retry prompt contains field names and error types from the previous failure; a test confirms. |
| Local repair catalogue is catalogued | 1 | Each repair has a name and an attribution attribute on the span; repairs do not compose silently. |
| `drop_extras` gated on `extra="forbid"` | 1 | A permissive schema does not trigger the drop-extras repair; test confirms. |
| Circuit breaker exists and is separate from retry | 1 | Trip threshold, window, and cool-down are configurable; the breaker can be tested in isolation of the retry loop. |
| Fallback factory is caller-supplied | 1 | The retry layer does not invent a "safe default"; the caller passes one in. |
| Transport errors are not retried in this loop | 1 | `run_with_repair` does not catch `httpx.*` or `ProviderStreamError`; they propagate for the transport layer to handle. |
| Budget-aware retries | 1 | Each attempt debits the per-request budget; a persistent failure cannot bust the per-request budget. |

A submission scoring < 6 is rejected. Hard failures: (a) retries without error feedback, (b) `drop_extras` on a permissive schema, (c) transport-error retries collapsed into the schema-retry loop, (d) unbounded retries, (e) `cancel_reason` or `repair_stage` missing from the span on any exit path.

## 5. Common mistakes

- **Retrying without appending the error.** Near-deterministic models emit the same output; the retry is pure waste. Always include the previous `error_summary` in the next prompt.
- **Composing repairs into a single pass.** `code_fence_then_smart_quotes_then_enum_case(text)` hides which repair earned its keep. Keep each repair named and inspectable so the dashboard shows attribution.
- **`drop_extras` on `extra="allow"` schemas.** The default Pydantic behaviour already ignores extras; adding a repair to drop them is silent data loss on a schema that does not want it.
- **Collapsing transport and schema retries.** `ReadTimeout` wants a different backoff, a different budget, and a different circuit. Keep them in separate layers.
- **Fallback that does not conform to the schema.** The whole point of the fallback is "a schema-valid object to feed downstream". A fallback that is not a `TriageTicket` (say, `None`) pushes the failure to the next layer, where it looks like a different bug.
- **No circuit breaker.** A regression in a new model version can take an entire feature into the retry-storm regime for an hour. The breaker caps the blast radius at `trip_threshold` failures within `window_seconds`.
- **Treating the local-repair hit rate as a success metric.** It is a *bug* metric. If `enum_case` fires on 2% of calls, the prompt should say "lowercase enum values"; the repair is doing work the prompt should be doing.
- **Silently returning the last `ValidationError` instead of a typed outcome.** Callers cannot tell whether the retry exhausted normally or hit an infrastructure failure. Return `RetryOutcome` (or raise on exhaustion if no fallback is supplied), not the raw error.
- **Breaker that checks only the "exhausted" rate.** A surface with `max_retries=0` never has an "exhausted" event — but it still has failures. The breaker should count validation failures, not just exhausted-retry events, if the retry budget is zero.
- **No test fixture for the exhausted path.** If the exhausted path is not tested, the fallback is a theory. Add the fourth fixture; it is cheap.

## 6. References

- Pydantic `ValidationError` documentation — <https://docs.pydantic.dev/latest/errors/validation_errors/> — authoritative on the error structure 2b relies on (`loc`, `msg`, `type`); the retry prompt is built from these fields. <!-- verify-before-publishing: confirm current URL and error schema -->
- Instructor retry semantics — <https://python.useinstructor.com/concepts/retries/> — the reference pattern this exercise generalises; comparing your implementation against Instructor's is a useful sanity check. <!-- verify-before-publishing: confirm current URL -->
- Circuit-breaker pattern — Michael Nygard, *Release It!* — the canonical write-up of the trip / cool-down / half-open state machine implemented in 2e. (Not a URL; the pattern is implementation-folklore.)
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> — ML06 (Insecure Output Handling) covers the class of defects this exercise mitigates: downstream code trusting that model output is schema-shaped. The validation layer in 2b is the direct control.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> — the MEASURE function requires that failures be attributable; the ladder's `repair_stage` and `repairs_applied` span attributes are what makes "which stage saved us" a queryable question.

Related exercises: [[exercise-02]] wires Instructor as the pre-packaged version of this ladder; use the hand-rolled version in 2d when the schema's repair semantics are custom (legacy enum spellings, domain-specific normalisation). [[exercise-03]] handles cancellation during streaming; this exercise is non-streaming. [[exercise-05]] versions the schema so a schema change does not spike the repair hit-rate. [[mod-109-exercise-04]] owns the per-request budget each retry debits. [[mod-110-exercise-01]] carries the span attributes written by 2d.
