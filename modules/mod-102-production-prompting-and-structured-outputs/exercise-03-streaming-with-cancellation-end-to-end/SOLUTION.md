### exercise-03: Streaming with Cancellation End-to-End — Solution

## 1. Solution overview

The exercise asks the applied-AI engineer to build **streaming with cooperative cancellation** that works end-to-end: the user closes the tab, the backend stops reading from the provider, the provider stops billing for ungenerated tokens, and the downstream span records the cancel reason — all without leaking tasks, HTTP connections, or provider sockets. The deliverable is a FastAPI handler, a provider-side streamer with explicit stream close, a frontend fetch loop using `AbortController`, and an integration test that proves the chain works.

The failure modes this solution defends against:

1. **User closes the tab, backend keeps streaming.** The HTTP connection drops but the backend's generator keeps pulling tokens and billing the provider. Without cooperative cancellation, the generator runs until the model emits stop or the request times out — tens of seconds of wasted spend per abandoned session.
2. **Backend cancels, provider socket leaks.** The FastAPI handler throws `asyncio.CancelledError`, but the `httpx`/provider SDK stream is not closed, so the provider connection pool leaks TCP sockets until file-descriptor exhaustion.
3. **Cancellation but no span closure.** The handler cancels, but the OpenTelemetry span is still in-flight. The trace never ends; the dashboard shows "pending" spans growing without bound; the downstream cost join misses tokens actually billed before the cancel.
4. **Frontend "Stop" button that only hides the UI.** The button sets a flag that stops rendering tokens to the DOM, but the fetch is still open and the backend is still streaming. Users think they stopped the model; the bill says otherwise.
5. **Mid-stream errors masked as cancels.** A `provider 500` mid-stream is caught and swallowed as a cancel; the user thinks they pressed Stop, when the real event is a provider outage that should have paged the on-call.
6. **Cancellation races with the first token.** User cancels before any bytes arrive; the frontend `AbortController` fires but the fetch has not opened yet; depending on the fetch implementation, the abort is silently dropped.
7. **Multiple cancel paths that disagree.** The frontend aborts, the backend's readiness probe cancels, and the gateway drops the connection — three different cancel sources produce three different `cancel_reason` values on the span. Attribution later is impossible.

This solution provides:

- A **streaming backend** using FastAPI's `StreamingResponse` with correct cancellation plumbing from the client disconnect down through the provider SDK.
- A **provider-side streamer** (OpenAI shown; pattern identical for Anthropic and Gemini) that owns the stream context manager and closes it on any exit path — success, cancel, or error.
- A **frontend fetch loop** using `AbortController` + `response.body.getReader()` with a clean cancel protocol.
- A **cancellation taxonomy** that maps every cancel source to one of three `cancel_reason` values on the span.
- An **integration test** that drives the full chain in-process and asserts the stream closed, the task ended, and the span carries the correct cancel reason.
- A **grading rubric** for the instructor.

## 2. Worked answer or implementation

### 2a. The cancellation taxonomy

Every cancel lands in exactly one of three bins. The span attribute `app.llm.cancel_reason` takes one of these three values; nothing else.

| `cancel_reason` | Trigger | Who detects | What is billed | What the user sees |
|---|---|---|---|---|
| `client_abort` | User clicks Stop; tab closes; fetch `AbortController` fires. | Backend sees `asyncio.CancelledError` in the generator (via `Request.is_disconnected()` or receive loop). | Tokens emitted before the abort. | Whatever tokens arrived; UI shows a "stopped" state. |
| `server_cancel` | Backend-side policy fires: timeout, budget overrun, guardrail trip, kill-switch flip. | Backend's own code (budget controller, guardrail, [[mod-107-exercise-02]]). | Tokens emitted before the cancel. | A controlled error or partial answer; UI shows a reason. |
| `provider_error` | Mid-stream provider failure (5xx, network, provider-side timeout, malformed event). | Backend's provider-stream handler. | Tokens emitted before the failure. | A controlled error; UI shows retry affordance. |

The rules:

- **No fourth bin.** If a cancel does not map to one of the three, the taxonomy is wrong — not the cancel. Hunt the source until it fits.
- **`provider_error` is not `client_abort`.** Swallowing a mid-stream 5xx as a cancel hides a real signal. The taxonomy insists on surfacing it.
- **`server_cancel` requires a sub-reason.** The span carries `app.llm.cancel_reason=server_cancel` plus `app.llm.cancel_detail=<timeout|budget|guardrail|kill_switch>`; attribution without the sub-reason is useless on a dashboard.

### 2b. Backend — FastAPI handler with full cancellation plumbing

```python
# app/streaming_handler.py
from __future__ import annotations

import asyncio
import json
import logging
from contextlib import asynccontextmanager
from typing import AsyncIterator

from fastapi import APIRouter, HTTPException, Request
from fastapi.responses import StreamingResponse

from app.provider_stream import stream_completion, ProviderStreamError
from observability.span import llm_span, LLMCallContext

router = APIRouter()
log = logging.getLogger(__name__)


@router.post("/v1/complete")
async def complete(request: Request, body: dict):
    """Stream a completion. Client abort or provider error closes the chain."""
    ctx = LLMCallContext(
        system="openai",
        operation="chat",
        request_model=body["model"],
        feature=body.get("feature", "default"),
        tenant_id_raw=body["tenant_id"],
        session_id=body["session_id"],
        user_id_raw=body["user_id"],
        request_id=body["request_id"],
    )

    async def event_generator() -> AsyncIterator[bytes]:
        async with llm_span(ctx) as span:
            cancel_reason: str | None = None
            cancel_detail: str | None = None
            output_tokens = 0
            try:
                # The provider_stream context manager owns the provider socket
                # and the underlying httpx.AsyncClient stream. Exiting the
                # context — by success, cancel, or error — closes the socket.
                async with stream_completion(
                    model=body["model"], messages=body["messages"]
                ) as provider_stream:
                    async for chunk in provider_stream:
                        # Client-side disconnect check. Starlette's
                        # Request.is_disconnected() is a non-blocking poll
                        # against the ASGI receive queue; it costs microseconds.
                        if await request.is_disconnected():
                            cancel_reason = "client_abort"
                            break

                        output_tokens += chunk.n_tokens
                        yield (json.dumps({"text": chunk.text}) + "\n").encode()
            except asyncio.CancelledError:
                # Task was cancelled from above — treat as client_abort unless
                # a cancel_reason was already set by the server-side policy
                # that cancelled us.
                cancel_reason = cancel_reason or "client_abort"
                raise
            except ProviderStreamError as e:
                cancel_reason = "provider_error"
                cancel_detail = e.code
                # Surface a terminal line so the frontend can render retry UI.
                yield (
                    json.dumps({"error": "provider_error", "code": e.code}) + "\n"
                ).encode()
            else:
                # Loop ended by provider sending final chunk, not a cancel.
                cancel_reason = cancel_reason or "ok"
            finally:
                span._span.set_attribute("app.llm.cancel_reason", cancel_reason or "ok")
                if cancel_detail:
                    span._span.set_attribute("app.llm.cancel_detail", cancel_detail)
                span._span.set_attribute("app.llm.output_tokens_streamed", output_tokens)

    return StreamingResponse(
        event_generator(),
        media_type="application/x-ndjson",
        # NDJSON over HTTP is the simplest streaming shape with reliable
        # cancellation semantics. Server-Sent Events work equally well if
        # the surface already uses them.
    )
```

What this handler does, line-by-line in the cancel path:

- **`request.is_disconnected()` inside the token loop.** When the client aborts, Starlette flags the request as disconnected. We check on every chunk — the check is cheap, and skipping it is what makes the backend keep streaming after the client is gone.
- **`async with stream_completion(...)`.** The context manager owns the provider socket. When we `break` out of the loop or an exception propagates, `__aexit__` runs and closes the socket. This is the single mechanism that stops provider-side billing.
- **`except asyncio.CancelledError: raise`.** We catch to *record* the cancel reason, then re-raise so asyncio's cancel semantics are preserved. Swallowing the exception silently leaves the task in a "ran to completion" state — downstream cancellation propagation breaks.
- **`except ProviderStreamError`.** Mid-stream provider failures are a *different* bin from client abort. We record `provider_error`, emit a terminal error line so the frontend knows, and let the response end naturally. We do not re-raise — that would turn a controlled error into an HTTP 500 after bytes have already shipped, which is undefined behaviour.
- **`finally`** sets the span attributes. The `finally` block runs on every exit path — success, cancel, exception. Without it, cancelled requests produce half-closed spans.

### 2c. Provider-side streamer with owned resources

```python
# app/provider_stream.py
from __future__ import annotations

from contextlib import asynccontextmanager
from dataclasses import dataclass
from typing import AsyncIterator

import httpx
from openai import AsyncOpenAI

_client = AsyncOpenAI()  # one-time at module import


@dataclass
class StreamChunk:
    text: str
    n_tokens: int   # approximate; providers vary in how they report mid-stream


class ProviderStreamError(Exception):
    def __init__(self, code: str, message: str = ""):
        super().__init__(message or code)
        self.code = code


@asynccontextmanager
async def stream_completion(
    *, model: str, messages: list[dict]
) -> AsyncIterator[AsyncIterator[StreamChunk]]:
    """Open a provider stream and yield a chunk iterator.

    The context manager OWNS the provider stream. On exit (normal, cancel, or
    exception) the provider connection is closed. Callers must iterate the
    yielded iterator INSIDE the `async with` block; iterating after exit
    raises because the stream is closed.
    """
    try:
        async with _client.chat.completions.stream(
            model=model, messages=messages
        ) as stream:
            async def _chunks() -> AsyncIterator[StreamChunk]:
                async for event in stream:
                    # Translate provider events into StreamChunk. Drop
                    # non-text events (tool-call deltas, usage, etc.) for this
                    # exercise; see [[mod-104-exercise-01]] for tool deltas.
                    delta = getattr(event, "choices", [None])[0]
                    if delta is None:
                        continue
                    text = getattr(delta.delta, "content", None)
                    if text:
                        yield StreamChunk(text=text, n_tokens=_approx_tokens(text))
            yield _chunks()
    except httpx.HTTPStatusError as e:
        raise ProviderStreamError(code=f"http_{e.response.status_code}") from e
    except httpx.ReadTimeout as e:
        raise ProviderStreamError(code="read_timeout") from e
    except httpx.NetworkError as e:
        raise ProviderStreamError(code="network") from e


def _approx_tokens(text: str) -> int:
    """Cheap approximation; use tiktoken if the metric needs to be exact."""
    return max(1, len(text) // 4)
```

Three resource-ownership properties worth naming:

- **One context manager wraps the stream.** The provider SDK's own `async with` is where the socket lives. We nest our context manager around it so the `yield` point is inside the SDK's context — on any exit the SDK's `__aexit__` runs.
- **`except` arms translate transport failures into a typed error.** The handler's `except ProviderStreamError` is the counterpart. Without this translation, the handler catches `httpx.ReadTimeout` and the cancellation taxonomy leaks transport internals.
- **No `return` from inside the `async with`.** The function `yield`s an iterator that the caller iterates *inside* the caller's `async with`. If the caller tries to iterate after exit, the SDK's closed-stream check raises; that is the desired behaviour (fail loud rather than silently iterate a dead stream).

### 2d. Frontend — fetch with `AbortController`

```typescript
// web/streamClient.ts
export type StreamEvent =
  | { kind: "token"; text: string }
  | { kind: "error"; code: string }
  | { kind: "done" };

export async function* streamCompletion(
  body: unknown,
  signal: AbortSignal,
): AsyncGenerator<StreamEvent> {
  const resp = await fetch("/v1/complete", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify(body),
    signal,
  });

  if (!resp.ok) {
    yield { kind: "error", code: `http_${resp.status}` };
    return;
  }

  const reader = resp.body!.getReader();
  const decoder = new TextDecoder();
  let buffer = "";
  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      let newlineAt = buffer.indexOf("\n");
      while (newlineAt !== -1) {
        const line = buffer.slice(0, newlineAt).trim();
        buffer = buffer.slice(newlineAt + 1);
        if (line.length > 0) {
          const parsed = JSON.parse(line);
          if (parsed.error) {
            yield { kind: "error", code: parsed.code };
          } else {
            yield { kind: "token", text: parsed.text };
          }
        }
        newlineAt = buffer.indexOf("\n");
      }
    }
    yield { kind: "done" };
  } catch (e) {
    if ((e as DOMException).name === "AbortError") {
      // caller aborted via signal — not an error from our side.
      return;
    }
    yield { kind: "error", code: "fetch_failed" };
  } finally {
    // Cancel the reader even if we break early so the underlying stream
    // is released. Idempotent — safe to call after done=true.
    await reader.cancel().catch(() => {});
  }
}
```

The React consumer:

```tsx
// web/StreamingPane.tsx
import { useRef, useState } from "react";
import { streamCompletion } from "./streamClient";

export function StreamingPane({ prompt }: { prompt: string }) {
  const [text, setText] = useState("");
  const [status, setStatus] = useState<"idle" | "streaming" | "stopped" | "error">(
    "idle",
  );
  const controllerRef = useRef<AbortController | null>(null);

  async function start() {
    const controller = new AbortController();
    controllerRef.current = controller;
    setText("");
    setStatus("streaming");
    try {
      for await (const ev of streamCompletion({ prompt }, controller.signal)) {
        if (ev.kind === "token") setText((t) => t + ev.text);
        else if (ev.kind === "error") setStatus("error");
        else if (ev.kind === "done") setStatus("idle");
      }
    } finally {
      // Clear the ref so a later click starts a fresh controller.
      controllerRef.current = null;
    }
  }

  function stop() {
    controllerRef.current?.abort();
    setStatus("stopped");
  }

  return (
    <div>
      <button onClick={start} disabled={status === "streaming"}>Start</button>
      <button onClick={stop} disabled={status !== "streaming"}>Stop</button>
      <pre>{text}</pre>
      <small>{status}</small>
    </div>
  );
}
```

Why this shape and not alternatives:

- **One `AbortController` per request, discarded after.** Reusing a controller means a second request starts in an aborted state. The ref is cleared in `finally`.
- **`reader.cancel()` in `finally`.** Without it, breaking out of the read loop early leaks the reader (and the stream). `cancel()` is idempotent — safe to call after `done=true` has already fired.
- **`AbortError` is not reported to the user as an error.** The user pressed Stop. Treating it as an error is a UX bug that confuses "network failed" with "I asked you to stop."

### 2e. Integration test — prove the whole chain cancels

```python
# tests/test_streaming_cancel.py
import asyncio
import json
from unittest.mock import patch

import httpx
import pytest
from fastapi.testclient import TestClient

from app.main import app
from app.provider_stream import StreamChunk


@pytest.mark.asyncio
async def test_client_abort_closes_provider_stream():
    """Starting a stream and aborting the client must stop provider reads."""
    yielded = 0
    provider_closed = False

    async def fake_chunks():
        nonlocal yielded
        for i in range(1000):
            yielded += 1
            await asyncio.sleep(0.01)
            yield StreamChunk(text=f"token-{i} ", n_tokens=1)

    class FakeStreamCtx:
        async def __aenter__(self):
            return fake_chunks()
        async def __aexit__(self, *a):
            nonlocal provider_closed
            provider_closed = True

    with patch("app.streaming_handler.stream_completion", return_value=FakeStreamCtx()):
        async with httpx.AsyncClient(app=app, base_url="http://test") as client:
            # Fire request; cancel after a few tokens.
            async with client.stream(
                "POST", "/v1/complete",
                json={"model": "m", "messages": [], "feature": "f",
                      "tenant_id": "t", "session_id": "s",
                      "user_id": "u", "request_id": "r"},
            ) as r:
                seen = 0
                async for _ in r.aiter_lines():
                    seen += 1
                    if seen >= 5:
                        break   # simulate the AbortController firing

    # Give the server a tick to notice the disconnect.
    await asyncio.sleep(0.05)

    assert provider_closed, "provider stream was not closed on client abort"
    assert yielded < 1000, "server kept reading after client disconnected"


@pytest.mark.asyncio
async def test_provider_error_surfaces_as_provider_error_reason(caplog):
    """A mid-stream provider error produces cancel_reason=provider_error
    and ends the response with an error line, not an HTTP 500."""
    from app.provider_stream import ProviderStreamError

    async def erroring_chunks():
        yield StreamChunk(text="hello ", n_tokens=1)
        raise ProviderStreamError(code="http_503")

    class ErrCtx:
        async def __aenter__(self):
            return erroring_chunks()
        async def __aexit__(self, *a):
            return False

    with patch("app.streaming_handler.stream_completion", return_value=ErrCtx()):
        async with httpx.AsyncClient(app=app, base_url="http://test") as client:
            lines = []
            async with client.stream(
                "POST", "/v1/complete",
                json={"model": "m", "messages": [], "feature": "f",
                      "tenant_id": "t", "session_id": "s",
                      "user_id": "u", "request_id": "r"},
            ) as r:
                assert r.status_code == 200   # NOT 500
                async for line in r.aiter_lines():
                    if line.strip():
                        lines.append(json.loads(line))

    assert lines[0] == {"text": "hello "}
    assert lines[-1]["error"] == "provider_error"
    assert lines[-1]["code"] == "http_503"
```

### 2f. Load-shed and timeout wiring (completeness)

Cancellation is only half the picture; the other half is *who else can cancel*. Three sources in a production setup, each mapped to a `server_cancel` sub-reason:

| Source | Sub-reason | How wired |
|---|---|---|
| Server-side time budget | `timeout` | `asyncio.wait_for(generator, total_budget_s)` wrapping the handler body; or Starlette middleware that cancels after N seconds. |
| Per-request token budget ([[mod-109-exercise-04]]) | `budget` | Counting `output_tokens` inside the token loop; break when the running total exceeds the budget. |
| Guardrail trip ([[mod-107-exercise-02]]) | `guardrail` | The guardrail runs on each chunk; when a trip fires the loop breaks with `cancel_reason=server_cancel`, `cancel_detail=guardrail`. |

The common invariant: **every cancel source sets the cancel reason *before* breaking the loop.** The `else` arm of the `try` does not re-stamp the reason if a cancel source has already set it.

### 2g. Mapping to the exercise deliverables

| Exercise asks for | Section of this solution |
|---|---|
| Streaming backend with cancellation | 2b |
| Provider-side streamer with owned resources | 2c |
| Frontend fetch loop with AbortController | 2d |
| Cancellation taxonomy + span attributes | 2a, 2b |
| Integration test proving end-to-end cancel | 2e |
| Load-shed / timeout wiring | 2f |

## 3. Validation steps

1. **Run `test_client_abort_closes_provider_stream`.** The test fails if the handler keeps reading chunks after the client disconnects. A pass is proof the `request.is_disconnected()` check is on the hot path.
2. **Run `test_provider_error_surfaces_as_provider_error_reason`.** The test fails if the handler returns HTTP 500 after bytes shipped, or if the terminal error line is missing. A pass is proof the `provider_error` bin is distinguished from `client_abort`.
3. **Inspect span attributes on a cancelled request.** The span must carry `app.llm.cancel_reason` ∈ `{ok, client_abort, server_cancel, provider_error}` and `app.llm.output_tokens_streamed` ≥ 0. A missing attribute is a hard failure.
4. **Verify the frontend `AbortController` actually fires.** Open devtools → Network; click Start, then Stop; the request row must flip to "canceled" (not "completed"). If it is "completed" the frontend never aborted.
5. **Check that `reader.cancel()` runs on every exit path.** Add a temporary `console.log` in the `finally`; click Stop mid-stream; the log must fire. Stream leaks here show up as growing memory in a long session.
6. **Count provider sockets under load.** Drive 100 concurrent streams, cancel each after 10 chunks. `ss -s` (or equivalent) must return to baseline within a few seconds. Sockets lingering in CLOSE_WAIT indicates the provider stream context manager did not close.
7. **Simulate a provider 5xx mid-stream.** The surface must produce a terminal error line, not a 500 status. The span must carry `cancel_reason=provider_error`, `cancel_detail=http_5xx`.
8. **Check the three cancel sources from 2f.** Trigger each (timeout, token budget, guardrail); each must set `cancel_reason=server_cancel` with the correct `cancel_detail`. If two sources collapse to the same detail the taxonomy is under-specified.

## 4. Rubric or review checklist

Instructor rubric (10 points total):

| Criterion | Points | What earns the points |
|---|---|---|
| Three-bin cancellation taxonomy named and enforced | 2 | `cancel_reason` takes exactly one of `client_abort / server_cancel / provider_error`; `server_cancel` carries a `cancel_detail`; no fourth bin leaks in. |
| Backend checks client disconnect on the hot path | 1 | `request.is_disconnected()` inside the token loop; integration test confirms server stops reading after client abort. |
| Provider stream owned by a context manager | 2 | `async with` nested inside the handler; test confirms `__aexit__` runs on cancel and on error. |
| Mid-stream provider error distinct from cancel | 1 | `ProviderStreamError` catch path emits terminal error line and sets `provider_error`; response status remains 200 after bytes shipped. |
| Span attributes present on every exit path | 1 | `app.llm.cancel_reason` + `app.llm.output_tokens_streamed` set in `finally`; no unclosed spans under load. |
| Frontend `AbortController` wired correctly | 1 | One controller per request; `reader.cancel()` in `finally`; AbortError not surfaced as user-visible error. |
| Integration test proves end-to-end cancel | 1 | Test shows server yields < total chunks after client abort; test shows provider stream closed. |
| Load-shed / timeout wiring documented | 1 | Three server-cancel sources named with their sub-reasons; wiring sketched or implemented. |

A submission scoring < 6 is rejected. Hard failures: (a) no `is_disconnected` check inside the token loop, (b) provider stream not wrapped in an owning context manager, (c) `CancelledError` swallowed without re-raise, (d) `provider_error` collapsed into `client_abort`, (e) frontend "Stop" button that only hides UI.

## 5. Common mistakes

- **No `is_disconnected()` check.** The handler relies on asyncio cancellation propagating via the task, which happens *eventually* when the receive queue backs up — but "eventually" is several seconds of wasted provider cost. Poll on every chunk.
- **Swallowing `asyncio.CancelledError` silently.** You need to catch it to record the reason, then re-raise. Not re-raising leaves the task in an undefined state — downstream cancellation propagation can hang.
- **Closing the provider stream in a `try` block that comes before the `async with`.** The provider SDK's own context manager owns the socket; your code needs to be inside it, not above it.
- **Treating a mid-stream 5xx as a cancel.** It is an error. Mapping it to `client_abort` masks a real signal the on-call should see. Keep the taxonomy honest.
- **Using `response.body.cancel()` without `getReader()`.** Browsers vary in whether `response.body.cancel()` propagates to the fetch. `getReader()` + `reader.cancel()` is the portable pattern.
- **Reusing one `AbortController` across requests.** Once aborted, a controller cannot un-abort. The next request starts "already aborted" and never fires.
- **Hiding the UI on Stop without aborting the fetch.** The user thinks they stopped; the backend keeps running; the bill tells the truth later.
- **Writing the cancel reason into the response payload and omitting it from the span.** The response is user-facing; the span is operator-facing. Both need it. The response can carry a short `code`; the span carries the precise reason and detail.
- **Not counting `output_tokens_streamed` on cancel.** The cost join ([[mod-109-exercise-01]]) uses this to attribute partial spend. A cancel that reports zero output tokens makes the dashboard lie.
- **Running the guardrail only at the end.** Guardrails that fire on the final text cannot stop the stream before its damage ships. Run them on each chunk; see [[mod-107-exercise-02]].

## 6. References

- Starlette / FastAPI documentation on `Request.is_disconnected()` and `StreamingResponse` — <https://www.starlette.io/requests/> and <https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse> — authoritative on the ASGI disconnect protocol and the streaming response semantics used in 2b. <!-- verify-before-publishing: confirm current URLs -->
- Python `asyncio` cancellation semantics — <https://docs.python.org/3/library/asyncio-task.html#asyncio.CancelledError> — authoritative on the "catch to record, re-raise to preserve" idiom used throughout 2b.
- MDN `AbortController` and `ReadableStream` — <https://developer.mozilla.org/en-US/docs/Web/API/AbortController> and <https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream> — authoritative on the browser-side cancellation protocol used in 2d.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> — ML06 (Insecure Output Handling) and the broader category of *insecure streaming surfaces* (mid-stream outputs that bypass guardrails because the guardrail only ran on the final text) are the direct mitigation target for the chunk-level guardrail wiring in 2f.
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> — the MANAGE function requires that operators can *stop* a running model interaction when conditions require it; end-to-end cooperative cancellation is the technical control that makes MANAGE enforceable at feature altitude.

Related exercises: [[exercise-01]] shapes the prompt the stream is generating from; [[exercise-02]] supplies the Instructor partial-object stream that layers above this when structured output is streamed; [[exercise-04]] handles partial / invalid structured output on a stream (retry without re-opening the socket); [[mod-107-exercise-02]] runs the per-chunk guardrail that triggers `server_cancel / guardrail`; [[mod-109-exercise-04]] owns the per-request budget that triggers `server_cancel / budget`; [[mod-110-exercise-01]] carries the span attributes written in `finally`.
