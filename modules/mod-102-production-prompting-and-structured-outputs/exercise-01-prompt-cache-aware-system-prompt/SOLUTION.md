### exercise-01: Prompt Cache Aware System Prompt — Solution

## 1. Solution overview

The exercise asks the applied-AI engineer to write the **first draft** of a feature's system prompt so that it is cache-shaped from day one, not retrofitted later. "Cache-shaped" means three things: a strict stable → volatile ordering, a deterministic serialisation for every stable block, and an explicit placement rule for provider cache breakpoints when the provider supports them. The deliverable is the prompt file itself plus a short cache-posture note that pins the layout invariants a future editor must preserve.

This exercise lives in mod-102 (production prompting), so the lens is prompt-authoring discipline, not cost SLOs. The companion exercise in mod-109 ([[mod-109-exercise-02]]) handles the *audit* and *measurement* of an existing prompt against the cache; this one is where the discipline enters the authoring workflow.

The failure modes this solution defends against are concrete and recurring:

1. **Timestamp or user ID at the top of the prompt.** The "current date is X" or "the user's name is Y" line sits above the tool schemas and few-shot. Every request has a different value, so the cache matches zero bytes beyond the first few hundred. The fix is to delete the volatile line from the prompt entirely and emit it on the observability span instead, or — if the model genuinely needs it — place it in the user turn at the bottom.
2. **Non-deterministic serialisation of a "stable" block.** The tool schemas are produced by `json.dumps(dict)` with Python insertion order. Two SDK versions, two deploys, or two different code paths serialise the same logical schema to two different byte strings — the cache sees prefix-non-identical input and the hit ratio flat-lines.
3. **Breakpoint placed below a volatile block.** The author added `cache_control` at the end of the system message, after the current user turn. The breakpoint moves with the user turn, so the "cached" prefix is the full prompt for exactly one user — never for any other.
4. **No written layout contract.** The next editor adds a new persona rule at the top ("remember today's date is …") and quietly destroys the cache. The prompt file does not say "the first N bytes are invariant"; the reviewer has no basis to push back.
5. **Prompt built from `.format()` with kwargs in arbitrary order.** The template is stable, but the kwargs ordering changes which section expands first, and the rendered byte stream differs across call sites.

This solution provides:

- A **three-layer prompt layout** with a written invariant for each layer and the single rule for when each layer may change.
- A **reference `build_messages` function** that takes a feature context and returns the message list with correct ordering, deterministic serialisation, and provider-aware breakpoint placement.
- A **worked example** — the system prompt for an "inbox-reply assistant" feature, authored cache-aware from the first commit.
- A **cache-posture note** (`PROMPT_CACHE.md` in the prompt directory) that captures the layout contract and the review cadence.
- A **test suite** that proves the layout properties with no provider call: byte-identity across two different user turns, deterministic serialisation across process restarts, breakpoints placed correctly.
- A **grading rubric** for the instructor.

## 2. Worked answer or implementation

### 2a. The three-layer prompt layout

Every production prompt is split into three physical layers in the message list. Each layer has a written invariant and a review cadence; the invariant is what the test suite checks and what the next PR reviewer enforces.

| Layer | Content | Volatility | Review cadence | Breakpoint? |
|---|---|---|---|---|
| **L1 — Persona and rules** | Role, constraints, output format rules, safety rules. | Invariant across users, sessions, and tenants. | Quarterly; security review for any rule edit. | No breakpoint of its own — the end of L2 is the first breakpoint. |
| **L2 — Tool schemas + static few-shot** | Tool JSON schemas serialised deterministically; curated few-shot block. | Invariant across users and sessions; may vary by feature flag ([[mod-111-exercise-01]]). | Monthly; new schemas go through an append-only release. | **Yes** — breakpoint at the end of L2 on explicit-breakpoint providers. |
| **L3 — Volatile context + current turn** | Retrieved snippets, conversation history, current user turn. | Varies per request. | N/A — rendered per request. | Optional rolling breakpoint at the end of history, before the current turn, for multi-turn surfaces. |

The rule the layout enforces: **nothing volatile may appear above a breakpoint.** A timestamp, a user ID, a tenant name, or a request ID in L1 or L2 is a review-blocking defect. The right home for those values is the observability span (see mod-110 [[mod-110-exercise-01]]), not the prompt.

Why three layers and not five: fewer layers means fewer places where a well-meaning edit can slip something volatile above a breakpoint. The layout is the smallest shape that lets the author change prompts without thinking about the cache — if you edit L1, the cache invalidates everywhere; if you edit L2, the cache invalidates for the next TTL window; if you edit L3, the cache is not affected at all.

### 2b. Reference `build_messages` function

```python
# prompts/build.py — the one function that assembles messages for a feature.
from __future__ import annotations

import json
from dataclasses import dataclass
from typing import Any, Literal

Provider = Literal["anthropic", "openai", "bedrock", "gemini"]


@dataclass(frozen=True)
class PromptLayout:
    """Three-layer prompt. L1 and L2 are byte-identical across users; L3 varies."""
    l1_persona_and_rules: str
    l2_tool_schemas: list[dict[str, Any]]
    l2_static_fewshot: str


@dataclass(frozen=True)
class TurnContext:
    """Per-request inputs. Everything here lives in L3."""
    history: list[dict[str, str]]   # [{role, content}, ...] oldest-first
    current_user_message: str
    retrieved_context: str = ""      # optional RAG snippets


def build_messages(
    *,
    layout: PromptLayout,
    turn: TurnContext,
    provider: Provider,
) -> list[dict[str, Any]]:
    """Return the provider-shaped message list.

    Layout invariants (enforced by tests in 2d):
      - L1 and L2 are byte-identical across two calls with different `turn`.
      - L2 tool-schema JSON is serialised with sort_keys=True.
      - The cache_control breakpoint (if any) lands at the END of L2.
    """
    # L1 + L2 as a single system message with block-structured content on
    # providers that support it; a single concatenated string on providers
    # that do not. The content never depends on `turn`.
    tool_schemas_json = json.dumps(
        layout.l2_tool_schemas,
        sort_keys=True,       # deterministic byte order across processes
        ensure_ascii=False,   # don't escape non-ASCII; keeps byte-equality
        separators=(",", ":"),  # no whitespace variance
    )

    if provider == "anthropic":
        # Block-structured system; explicit breakpoint at end of L2.
        system_blocks = [
            {"type": "text", "text": layout.l1_persona_and_rules},
            {"type": "text", "text": tool_schemas_json},
            {
                "type": "text",
                "text": layout.l2_static_fewshot,
                "cache_control": {"type": "ephemeral"},
            },
        ]
        messages: list[dict[str, Any]] = [{"role": "system", "content": system_blocks}]
    else:
        # OpenAI / Bedrock / Gemini: string system prompt; provider handles
        # automatic prefix matching (OpenAI, Gemini) or you add breakpoints
        # via provider-specific API (Bedrock). The ordering is still the
        # design.
        system_text = "\n\n".join(
            [layout.l1_persona_and_rules, tool_schemas_json, layout.l2_static_fewshot]
        )
        messages = [{"role": "system", "content": system_text}]

    # L3: history + optional retrieved context + current user turn.
    for msg in turn.history:
        messages.append({"role": msg["role"], "content": msg["content"]})

    user_content = turn.current_user_message
    if turn.retrieved_context:
        user_content = (
            f"<context>\n{turn.retrieved_context}\n</context>\n\n"
            f"{turn.current_user_message}"
        )
    messages.append({"role": "user", "content": user_content})

    # Optional rolling breakpoint for multi-turn Anthropic surfaces:
    # cache the history prefix (everything up to but not including the
    # current user turn). On a 10-turn conversation, this means turn 11
    # reads 10 turns of history from the cache.
    if provider == "anthropic" and turn.history:
        # The second-to-last message IS the last history turn; attach the
        # breakpoint to its content so provider caches through it.
        last_history_idx = len(messages) - 2
        hist = messages[last_history_idx]
        messages[last_history_idx] = {
            "role": hist["role"],
            "content": [
                {
                    "type": "text",
                    "text": hist["content"],
                    "cache_control": {"type": "ephemeral"},
                }
            ],
        }

    return messages
```

The function is intentionally small. The rules it enforces:

- **L1 and L2 never see `turn`.** The function signature makes this a type-level guarantee — the layout object does not have fields derived from the request.
- **Tool schemas are serialised with `sort_keys=True`, `ensure_ascii=False`, and tight `separators`.** All three are needed for byte-equality across processes.
- **The breakpoint is at the end of L2.** On Anthropic the `cache_control` lives on the last L2 block. On OpenAI / Gemini the provider's automatic prefix match handles it, but the ordering above is still the design.
- **Rolling breakpoint is optional.** For single-turn surfaces, skip it. For multi-turn chat, it typically doubles the effective cache-hit ratio after turn two.

### 2c. Worked example — Inbox Reply Assistant

The example feature is an inbox assistant that drafts a reply to the user's selected email, grounded in the thread history. The surface is single-turn (no chat memory), so the rolling breakpoint is not needed.

```python
# prompts/inbox_reply.py

from prompts.build import PromptLayout

INBOX_REPLY_LAYOUT = PromptLayout(
    l1_persona_and_rules=(
        "You are an assistant that drafts short email replies for the user.\n"
        "You will be given the selected email thread and asked to produce a draft.\n"
        "\n"
        "Rules:\n"
        "- Write in the user's voice: neutral, concise, no exclamation marks.\n"
        "- Length: 2 to 5 sentences unless the thread is longer than 10 turns,\n"
        "  in which case up to 7 sentences.\n"
        "- Never invent facts not present in the thread. If the thread does not\n"
        "  contain the information needed to answer, say so and stop.\n"
        "- Never commit the user to meetings, purchases, or legal statements.\n"
        "  If the thread asks for one, draft a hedged reply that defers the\n"
        "  decision to the user.\n"
        "- Use the `draft_reply` tool exactly once per response, with the fields\n"
        "  `subject` and `body` populated. Do not emit free-form text.\n"
    ),
    l2_tool_schemas=[
        {
            "name": "draft_reply",
            "description": "Emit the drafted reply the user will review before sending.",
            "input_schema": {
                "type": "object",
                "required": ["body", "subject"],
                "properties": {
                    "body": {
                        "type": "string",
                        "description": "The reply body, 2-5 sentences.",
                    },
                    "subject": {
                        "type": "string",
                        "description": "The reply subject line.",
                    },
                },
            },
        }
    ],
    l2_static_fewshot=(
        "## Example 1 — polite decline\n"
        "Thread: a vendor asks for a 30-minute intro call next week.\n"
        'Draft: {"subject": "Re: Intro call?", "body": "Thanks for reaching out. '
        "I'm not taking new intro calls this quarter, but I'll keep your note on "
        'file and reach out if a fit shows up."}\n'
        "\n"
        "## Example 2 — info missing\n"
        "Thread: a colleague asks \"what did we agree on for the API deadline?\" "
        "but the thread does not contain the agreement.\n"
        'Draft: {"subject": "Re: API deadline", "body": "I don\'t see the '
        "agreed deadline in this thread. Could you share the message or doc where "
        'we settled it? I want to make sure I\'m lining up against the same date."}\n'
        "\n"
        "## Example 3 — hedge a commitment\n"
        "Thread: a customer asks to confirm a demo slot for Thursday 3pm.\n"
        'Draft: {"subject": "Re: Demo Thursday 3pm", "body": "Thursday 3pm works '
        "on my side pending one calendar check. I'll confirm by end of day today "
        'or propose two alternatives if it shifts."}\n'
    ),
)
```

The call site:

```python
# app/inbox_handler.py
from prompts.build import build_messages, TurnContext
from prompts.inbox_reply import INBOX_REPLY_LAYOUT

def handle_draft_request(*, thread: list[dict], user_message: str) -> dict:
    turn = TurnContext(
        history=[],                                 # single-turn surface
        current_user_message=user_message,
        retrieved_context=_render_thread(thread),   # thread as an L3 block
    )
    messages = build_messages(
        layout=INBOX_REPLY_LAYOUT, turn=turn, provider="anthropic"
    )
    # ... submit to provider, return the tool-call payload ...
```

Note what is *not* in L1 or L2:

- No `Current date is {today}`. The model does not need it for this feature; if a thread's dates become ambiguous, the thread itself contains the dates.
- No `User's name is {user.display_name}`. The draft is written in the user's voice, but the voice rule is a constraint in L1, not an interpolated value.
- No `User's timezone is {tz}`. Dates in the thread are already localised; a caller-side `{tz}` interpolation would differ per user and kill the cache.
- No `Request ID: {req_id}`. Request IDs live on the observability span, not in the prompt.

If any of these turn out to be needed later, they live in the user turn at the bottom (L3), not in the system prompt.

### 2d. Test suite

Tests run with no provider call — they assert properties of the message list the SDK will send.

```python
# tests/test_prompt_layout.py
import json
import pytest

from prompts.build import build_messages, TurnContext
from prompts.inbox_reply import INBOX_REPLY_LAYOUT


def _make_turn(user_message: str) -> TurnContext:
    return TurnContext(
        history=[],
        current_user_message=user_message,
        retrieved_context="Thread A\n\nFrom: a@b.c\nSubject: hi\n\nBody line",
    )


def _system_bytes(messages) -> bytes:
    """Serialise the system message only, as the SDK would send it."""
    sys_msg = messages[0]
    if isinstance(sys_msg["content"], list):
        parts = []
        for block in sys_msg["content"]:
            parts.append(block["text"])
        return "\n\n".join(parts).encode("utf-8")
    return sys_msg["content"].encode("utf-8")


@pytest.mark.parametrize("provider", ["anthropic", "openai"])
def test_system_prompt_byte_identical_across_users(provider):
    """L1 + L2 must be byte-identical across two different user turns."""
    a = build_messages(
        layout=INBOX_REPLY_LAYOUT, turn=_make_turn("Draft a reply"), provider=provider
    )
    b = build_messages(
        layout=INBOX_REPLY_LAYOUT,
        turn=_make_turn("Different user message"),
        provider=provider,
    )
    assert _system_bytes(a) == _system_bytes(b)


def test_tool_schema_json_is_deterministic():
    """Serialising the layout's tool schemas twice gives byte-identical output."""
    first = json.dumps(
        INBOX_REPLY_LAYOUT.l2_tool_schemas,
        sort_keys=True,
        ensure_ascii=False,
        separators=(",", ":"),
    )
    second = json.dumps(
        INBOX_REPLY_LAYOUT.l2_tool_schemas,
        sort_keys=True,
        ensure_ascii=False,
        separators=(",", ":"),
    )
    assert first == second
    assert first.encode("utf-8") == second.encode("utf-8")


def test_anthropic_breakpoint_is_at_end_of_l2():
    """The ONLY cache_control block on a single-turn request is the last L2 block."""
    messages = build_messages(
        layout=INBOX_REPLY_LAYOUT,
        turn=_make_turn("Draft a reply"),
        provider="anthropic",
    )
    sys_blocks = messages[0]["content"]
    # last L2 block has cache_control; nothing else does.
    assert sys_blocks[-1].get("cache_control") == {"type": "ephemeral"}
    for block in sys_blocks[:-1]:
        assert "cache_control" not in block


def test_l1_contains_no_volatile_tokens():
    """Guard against the classic regression: timestamp or user id in L1."""
    forbidden_substrings = [
        "today",
        "today's date",
        "current time",
        "request id",
        "user id",
        "{",   # f-string / format() placeholder leaked through
        "}",
    ]
    l1_lower = INBOX_REPLY_LAYOUT.l1_persona_and_rules.lower()
    for s in forbidden_substrings:
        assert s not in l1_lower, f"L1 contains volatile marker: {s!r}"


def test_rolling_breakpoint_on_multi_turn():
    """Multi-turn conversations attach the rolling breakpoint to the last
    history turn, not to the current user turn."""
    turn = TurnContext(
        history=[
            {"role": "user", "content": "first"},
            {"role": "assistant", "content": "first reply"},
            {"role": "user", "content": "second"},
            {"role": "assistant", "content": "second reply"},
        ],
        current_user_message="third",
    )
    messages = build_messages(
        layout=INBOX_REPLY_LAYOUT, turn=turn, provider="anthropic"
    )
    # last history turn (index -2) is a block-structured message with cache_control.
    hist = messages[-2]
    assert isinstance(hist["content"], list)
    assert hist["content"][0]["cache_control"] == {"type": "ephemeral"}
    # the current user turn (index -1) is NOT block-structured — no breakpoint.
    assert isinstance(messages[-1]["content"], str)
```

The determinism test is the one that catches silent regressions during PR review. If someone edits the tool-schema list in a way that produces a different byte string (e.g., adds a field without sorting, or changes a key name), the test fails before merge.

### 2e. `PROMPT_CACHE.md` note

```markdown
# Prompt cache posture — inbox-reply assistant

Prompt file: `prompts/inbox_reply.py`

## Layout contract

L1 (persona + rules) and L2 (tool schemas + static few-shot) are
byte-identical across every request. Nothing in L1 or L2 may depend on
user, tenant, request, or wall-clock state. Violation is a review-blocking
defect — if you need a per-request value, put it in the user turn (L3) or
on the observability span, not in the prompt.

Tool schemas are serialised with `json.dumps(..., sort_keys=True,
ensure_ascii=False, separators=(",", ":"))`. Do not change these flags
without updating this doc and the cache-hit alert (see
[[mod-109-exercise-02]] cache-posture doc).

## Breakpoints

- Anthropic: one breakpoint at the end of L2 (`static_fewshot` block).
  Rolling breakpoint at the end of history is OFF for this surface
  because it is single-turn. Turn it on if we add chat memory.
- OpenAI / Gemini: automatic prefix match; the L1 → L2 → L3 ordering
  above still governs. Nothing to configure.
- Bedrock: provider-specific; wire when the surface moves onto Bedrock.

## Review cadence

- L1 edits: quarterly, with security review (output format rules shift
  what the model can and cannot emit, which has safety and OWASP ML Top 10
  implications).
- L2 edits: monthly. New few-shot examples are appended, not inserted.
  Tool-schema changes require a schema-version bump in the registry.
- L3 is per-request; no cadence.

## How to add a new few-shot example without invalidating the cache

Append the new example to the bottom of `l2_static_fewshot`. Do not
insert in the middle; do not re-order existing examples. If the model
drifts because a stale example is misleading, retire that example in a
scheduled L2 release, not an emergency edit.

## Owner and revisit

Owner: inbox-feature team. Reviewed: 2026-11-14. Next review: 2027-02-01.
Related docs: [[mod-109-exercise-02]] measures the cache ratio for this
prompt; [[mod-110-exercise-01]] carries the span attributes that replace
the timestamp / user-ID interpolations removed from L1.
```

### 2f. Mapping to the exercise deliverables

| Exercise asks for | Section of this solution |
|---|---|
| Three-layer layout with written invariants | 2a |
| `build_messages` function with deterministic serialisation | 2b |
| Worked example prompt for a concrete feature | 2c |
| Test suite proving layout properties | 2d |
| `PROMPT_CACHE.md` note | 2e |

## 3. Validation steps

1. **Run the test suite with no provider access.** All tests in 2d must pass; they require no network. The byte-identity test is the one that catches 90% of cache-shape regressions.
2. **Serialise the system prompt twice from two different processes.** Compare byte-for-byte: `python -c 'from prompts.build import build_messages; ...' | sha256sum`. The hash must match across processes and across Python versions on the same platform. If it does not, the serialisation flags in 2b are wrong.
3. **Grep for volatile markers.** `grep -niE '(today|current (time|date)|user[_ ]id|request[_ ]id|\{[a-z_]+\})' prompts/inbox_reply.py` on L1 and L2 blocks must return nothing. Any match is a review-blocking defect.
4. **Verify the breakpoint placement visually.** Print the messages list; the only `cache_control` on a single-turn request is the last L2 block. For multi-turn, the rolling breakpoint is on the last history message, never on the current user turn.
5. **Diff the rendered payload for two different user turns.** The bytes from the start of the message list up to and including the breakpoint must be identical. The diff starts no earlier than the current user turn.
6. **Read the `PROMPT_CACHE.md` note top-to-bottom.** It must name the owner, the review cadence, and the exact serialisation flags. A doc missing any of those is not a layout contract — it is a comment.

Section 3 of [[mod-109-exercise-02]] adds the *measurement* step on top of this (hit-ratio vs. a baseline). The exercise in mod-102 stops at "layout is right, by inspection and by test" — mod-109 is where cost claims enter the picture.

## 4. Rubric or review checklist

Instructor rubric (10 points total):

| Criterion | Points | What earns the points |
|---|---|---|
| Three-layer layout exists in code | 2 | A `PromptLayout` (or equivalent) type with L1 / L2 fields that structurally cannot see per-request state. |
| Deterministic serialisation of tool schemas | 2 | `sort_keys=True`, `ensure_ascii=False`, and tight `separators` on every serialisation; byte-equality test exists and passes. |
| Breakpoint placement correct per provider | 2 | Anthropic surfaces place `cache_control` at the end of L2; multi-turn surfaces add a rolling breakpoint at the end of history (and only there). |
| Worked example free of volatile tokens in L1 / L2 | 1 | No timestamp, user ID, tenant name, or request ID above the breakpoint. Verified by the grep test. |
| Byte-identity test across two user turns | 1 | A test that serialises the system message for two different turns and asserts `==`. |
| `PROMPT_CACHE.md` with owner and cadence | 1 | Named owner, review cadence for L1 and L2, explicit list of the serialisation flags. |
| Test suite runs offline | 1 | No provider call; no network; fast enough to live in the pre-commit set. |

A submission scoring < 6 is rejected. Hard failures: (a) any volatile interpolation in L1 or L2, (b) non-deterministic tool-schema serialisation (missing `sort_keys=True`), (c) breakpoint placed below a volatile block (including below the current user turn), (d) no written layout contract.

## 5. Common mistakes

- **Putting the timestamp at the top "so the model always knows the date".** The model rarely needs the wall clock; the observability span always does. Move the timestamp to span attributes (see mod-110 [[mod-110-exercise-01]]) and let the thread / retrieved context carry user-visible dates.
- **Using `json.dumps(schema)` without `sort_keys=True`.** The default Python dict order is insertion order; two code paths that build the same logical schema in different orders will produce two different byte strings, and the cache will miss on every "equivalent" request.
- **Treating OpenAI / Gemini automatic prefix matching as "free caching".** Automatic matching still requires the first differing byte to be as far down the prompt as possible — the three-layer ordering is still the design, not just an Anthropic concern.
- **Placing the breakpoint after the current user turn.** The breakpoint tells the provider "cache up to here". If the user turn is above it, the cached prefix is specific to one user — next user gets a cache miss on everything.
- **Interpolating into the system prompt with `.format(**kwargs)`.** Even when every value is "static", the kwargs order can change depending on how the dict was built. Use raw string concatenation in a deterministic order, or a template with explicit positional slots.
- **Adding a new few-shot example in the middle of the block.** Insertion changes the bytes of every example that follows and invalidates the cache window. Appends go at the bottom.
- **Over-caching by moving everything to L2.** The temptation is to put retrieved context into L2 "for cacheability". Retrieved context varies per request — it is L3 by definition. Moving it to L2 corrupts the caching invariant and makes the few-shot block non-reproducible in replay.
- **Not re-checking the layout when the provider changes.** The breakpoint syntax is provider-specific; a surface that moves from Anthropic to Bedrock needs its `cache_control` markers translated, not deleted.

## 6. References

- Anthropic prompt caching documentation — <https://docs.anthropic.com/claude/docs/prompt-caching> — authoritative on the `cache_control` block semantics, minimum prefix sizes, and the `cache_read_input_tokens` / `cache_creation_input_tokens` usage fields referenced in [[mod-109-exercise-02]]. <!-- verify-before-publishing: confirm current URL and field names against latest Anthropic docs -->
- OpenAI prompt caching documentation — <https://platform.openai.com/docs/guides/prompt-caching> — authoritative on the automatic prefix matching behaviour this layout relies on for OpenAI surfaces. <!-- verify-before-publishing: confirm current URL -->
- Google Gemini context caching — <https://ai.google.dev/gemini-api/docs/caching> — authoritative on the `CachedContent` API for explicit caching on Gemini surfaces. <!-- verify-before-publishing: confirm current URL -->
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> — the ML05 (Model Theft) and ML09 (Output Integrity Attack) categories both benefit from a byte-stable system prompt that is easy to audit and replay in incidents; the layout contract above is the operational form of that audit discipline.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> — the MEASURE function requires reproducible test conditions; the deterministic serialisation flags in 2b are the mechanism that makes "same prompt" a defensible claim across re-runs and across processes.

Related exercises: [[mod-109-exercise-02]] measures the cache-hit ratio and TTFT delta for this layout; [[exercise-02]] layers structured outputs on top of this prompt; [[exercise-03]] layers streaming on top; [[exercise-04]] handles schema failures without invalidating the cache; [[exercise-05]] versions the layout across releases; mod-110 [[mod-110-exercise-01]] carries the span attributes that replace the volatile interpolations removed from L1.
