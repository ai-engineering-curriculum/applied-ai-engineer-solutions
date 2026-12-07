### exercise-05: Prompt Versioning And Rollback — Solution

## 1. Solution overview

The exercise asks the applied-AI engineer to put a **prompt versioning discipline** in the authoring workflow so that *every* prompt change is a new addressable version — and so that "roll back to the previous version" is a one-line pointer flip, not a git-revert-and-redeploy. The lens of this exercise is mod-102 (production prompting), so the deliverable is the **versioning scheme** itself: how versions are named, when a bump is required, what gets hashed, how templates and variables are separated, how versions sit on disk, how call sites pin versions, and how reviews diff them. The companion exercise in mod-111 ([[mod-111-exercise-04]]) builds the *hot-rollback operational substrate* (SLA, runbook, drill) on top of this versioning scheme; that layer only works if versioning is correct here.

The failure modes this solution defends against:

1. **Prompts stored as Python string literals.** `SYSTEM_PROMPT = "You are …"` edited in place across PRs. The "version" is the git SHA of the repo at the time, but the call site has no way to request "the prompt from last week" short of a full deploy from a tagged commit. Rollback is a deploy.
2. **Version id is the git tag, not an in-process identifier.** The production container holds exactly one version; there is no runtime way to send 10% of users to the older version. A/B tests and canary rollouts require shipping two parallel container images.
3. **Mutating an existing version.** A hot-fix edits `support_answer_v14.yaml` in place. The version the retro will examine is no longer the version that ran. The failure is unreproducible.
4. **Version id is a substring of the template.** `prompt_id = "v14-polite-reply"`. A whitespace fix changes the template but not the id; now two different prompts share one id. Every observability join against the id is poisoned.
5. **Rendered-prompt hashing.** The hash is computed *after* variable interpolation, so every user gets a different "version". The id goes unbounded; dashboards show "107,312 distinct prompt versions this hour".
6. **Template-only hashing that drops the schema.** The output schema (the Pydantic model in [[exercise-02]], the retry/repair ladder in [[exercise-04]]) is part of the prompt contract; a prompt bump that keeps the template but changes the schema reads as "same prompt" to the dashboard. The next schema change is unattributable.
7. **Non-deterministic serialisation inside the template.** A prompt that embeds a tool-schema JSON blob produced by `json.dumps(dict)` gets a different byte string across Python versions. The version hash changes without a semantic edit; the cache-hit ratio collapses. (This is the exact same defect as the one [[exercise-01]] fixes; versioning inherits the discipline.)
8. **Call sites that select a prompt by substring match or env var string.** `prompt = PROMPTS["concise" if cohort else "default"]` and the "v14 → v15" rename breaks the branch silently.
9. **No written policy for when to bump.** Two engineers disagree about whether a whitespace change warrants a bump; one bumps, the other doesn't; the registry is a forest of nearly-identical versions, half of which never ran.
10. **Rollback target is unspecified.** The runbook says "roll back the prompt" but not *to what version*. On-call picks the second-most-recent, which was also bad.

This solution provides:

- A **three-level versioning policy** — MAJOR / MINOR / PATCH — with a written rule for when each bump is required and who must approve.
- A **prompt-record data structure** that content-addresses the template, co-pins the output-schema fingerprint, and carries the intent + review metadata.
- An **on-disk layout** (one file per version under `prompts/versions/`, append-only) that git review can diff cleanly.
- A **variable-vs-template split** that keeps the content-addressed hash invariant across users while still letting the call site interpolate per-request context.
- A **call-site API** that pins a version by id (never by substring) and refuses to silently fall back when the id is unknown.
- A **"rollback is a pointer flip" implementation** that treats the LKG id as the single source of truth and treats the call-site version as a flag-overridable pointer ([[mod-111-exercise-01]]).
- A **review workflow** (CODEOWNERS + diff tool + bump linter) that enforces the bump policy mechanically.
- A **worked example** — `support_answer` across versions v14 → v15 → v15-bad → rollback-to-v14 — that walks the full lifecycle.
- A **grading rubric** for the instructor.

The lesson the exercise defends: *a prompt change is a production change.* If a production change cannot be named, pinned, and reverted without a redeploy, the prompt is not under version control — it is under source control, which is a strictly weaker property.

## 2. Worked answer or implementation

### 2a. The three-level versioning policy

Every prompt change lands in exactly one bump class. The author declares the class in the PR description; the bump-linter in 2g enforces that the file changes are consistent with the declared bump.

| Bump | Trigger | Who must approve | Observable effect |
|---|---|---|---|
| **MAJOR** | The output *contract* changes: tool schema fields added/removed/renamed; output-schema (Pydantic model) changed in a non-backwards-compatible way; the behaviour the surface depends on changes meaning (e.g., "concise" now means "one sentence" not "three"). | Feature owner + the downstream owner(s) that consume the output. | Downstream code must be prepared to handle both the old and the new output shape, OR the surface must be updated atomically with the bump. Eval bars reset — a MAJOR cannot inherit a prior pass. |
| **MINOR** | Semantic edit that preserves the contract: new persona rule, reworded few-shot, new safety rule, added guardrail phrasing. Output shape unchanged. | Feature owner. | Eval must be re-run; gates from [[mod-106-exercise-04]] must still pass. No downstream code change required. |
| **PATCH** | Byte-level edits with no semantic effect: fixing a typo in a comment inside the template, whitespace normalisation, re-ordering an enumerated list in a way the eval confirms is equivalent. | Feature owner (self-merge allowed if eval passes). | Eval must still pass but no new signoff is required. PATCH is the ONLY bump that may be auto-applied by tooling (e.g., a `black`-equivalent for prompts). |

Two invariants the policy enforces:

- **A no-op edit is not zero-cost.** Even a PATCH bumps the version id, because the on-disk file's content hash changes, and the content hash IS the id. The alternative — "allow in-place edits for truly no-op changes" — removes every mechanical guardrail: any edit can be framed as "no-op" if you are the one framing it.
- **A bump is a new file, not an edit.** The on-disk layout (2c) is append-only. Editing `support_answer_v14.yaml` in a way that changes the template bytes is a review-blocking defect regardless of bump class.

### 2b. The prompt record

The id is content-addressed: `id = sha256(template)[:12]`. But the record also carries a human-readable name (`support_answer_v14`) that the runbook and flag registry index on. Both are first-class; both are checked on add.

```python
# prompts/version.py — the prompt record and its invariants.
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass, field
from datetime import date
from typing import Any

_ID_LEN = 12


def _canonical_template_bytes(template: str) -> bytes:
    """What goes into the content hash. See 2d for the variables split."""
    return template.encode("utf-8")


def _canonical_schema_bytes(output_schema: dict | None) -> bytes:
    """Deterministic JSON. Same rules as prompts/build.py in [[exercise-01]].
    None → empty bytes (no schema contract pinned)."""
    if output_schema is None:
        return b""
    return json.dumps(
        output_schema, sort_keys=True, ensure_ascii=False, separators=(",", ":")
    ).encode("utf-8")


def content_id(template: str, output_schema: dict | None) -> str:
    """Content hash spans template AND output schema. See failure mode 6:
    bumping the schema without bumping the id poisons attribution."""
    h = hashlib.sha256()
    h.update(_canonical_template_bytes(template))
    h.update(b"\x00")              # domain separator
    h.update(_canonical_schema_bytes(output_schema))
    return h.hexdigest()[:_ID_LEN]


@dataclass(frozen=True)
class PromptRecord:
    # Human-friendly, monotonic; indexed by runbook/flag/LKG docs.
    prompt_id: str

    # Content-addressed. id = sha256(template || schema)[:12]. Immutable.
    content_id: str

    # The versioned payload.
    template: str                  # the string with {placeholders}; see 2d
    output_schema: dict | None     # Pydantic model_json_schema() or None

    # Provenance.
    author: str
    created_at: date
    bump: str                      # "MAJOR" | "MINOR" | "PATCH"
    intent: str                    # one-line statement of what this version is for
    parent_prompt_id: str | None   # the immediately preceding version in this line

    # Lifecycle.
    deprecated_reason: str | None = None
    deprecated_at: date | None = None

    # Review metadata.
    reviewers: tuple[str, ...] = field(default_factory=tuple)
    eval_run_id: str | None = None    # pointer to mod-106 eval that signed this off
```

Design choices this encodes:

- **`prompt_id` is human-friendly and MONOTONIC.** `support_answer_v14`, `support_answer_v15`. The runbook ([[mod-111-exercise-04]]) says "roll back to v14" and humans need to recognise the id at 3 AM.
- **`content_id` spans template AND schema.** Failure mode 6. If a MAJOR bump changes only the schema, the content_id *must* change — so a dashboard filter by `app.prompt.template_hash` sees the schema flip too.
- **`parent_prompt_id` chains the line.** The retro of a bad v15 needs to know what v15 inherited from; `git log` is a weaker answer because the prompt is a single file per version, not a history on one file.
- **`bump` is a dataclass field, not inferred.** The linter in 2g checks the declared `bump` against the diff; the field being explicit makes "what did the author claim?" and "what did they actually change?" two separate questions.
- **`eval_run_id` is required for MINOR and MAJOR.** The bump policy says eval must be re-run; the record carries the pointer so a future review can click through.

### 2c. On-disk layout — one file per version, append-only

```
prompts/
└── versions/
    ├── README.md                     # the policy from 2a, copy-pasted
    ├── support_answer_v14.yaml       # LKG — CURRENTLY PINNED
    ├── support_answer_v15.yaml       # candidate
    └── support_answer_v15_bad.yaml   # deprecated, kept in registry per append-only
```

```yaml
# prompts/versions/support_answer_v14.yaml
prompt_id: support_answer_v14
author: applied-ai-team
created_at: 2026-06-12
bump: MAJOR
intent: >
  Baseline production answerer. 2-4 sentences, one concrete next step.
  Established after the mod-106 offline eval gate landed.
parent_prompt_id: support_answer_v13
reviewers: [jferguson, applied-ai-team]
eval_run_id: eval-2026-06-11-support_answer_v14
template: |
  You are a helpful support assistant.
  Answer the user's question using the retrieved docs in <context>.
  Reply in 2 to 4 sentences. End with one concrete next step.
  Do not invent facts not present in <context>. If the context does not
  answer the question, say so and stop.
output_schema:
  type: object
  required: [answer, next_step]
  additionalProperties: false
  properties:
    answer:
      type: string
      description: 2-4 sentence answer grounded in <context>.
    next_step:
      type: string
      description: One concrete follow-up the user can take.
```

```yaml
# prompts/versions/support_answer_v15.yaml
prompt_id: support_answer_v15
author: applied-ai-team
created_at: 2026-11-10
bump: MINOR
intent: >
  Tighter tone: strip hedging language, reduce "generally"/"typically".
  Schema unchanged; evals re-run and pass.
parent_prompt_id: support_answer_v14
reviewers: [applied-ai-team]
eval_run_id: eval-2026-11-10-support_answer_v15
template: |
  You are a direct, helpful support assistant.
  Answer the user's question using the retrieved docs in <context>.
  Reply in 2 to 4 sentences. End with one concrete next step.
  Do not invent facts not present in <context>. If the context does not
  answer the question, say so and stop.
  Avoid hedging phrases ("generally", "typically", "it depends"); state the
  specific answer the <context> supports.
output_schema:
  # byte-identical to v14 for a MINOR bump
  type: object
  required: [answer, next_step]
  additionalProperties: false
  properties:
    answer: {type: string, description: 2-4 sentence answer grounded in <context>.}
    next_step: {type: string, description: One concrete follow-up the user can take.}
```

```yaml
# prompts/versions/support_answer_v15_bad.yaml
# DELIBERATELY BROKEN — used by the mod-111 ex-04 rollback drill.
# This file is READ ONLY in the registry. It MUST NOT be deleted — the
# rollback retro needs the exact text.
prompt_id: support_answer_v15_bad
author: applied-ai-team
created_at: 2026-11-14
bump: MAJOR
intent: >
  Drill fixture. Deliberately refuses to answer — used to validate that
  the rollback SLA actually works end-to-end. See mod-111 [[exercise-04]].
parent_prompt_id: support_answer_v14
reviewers: [jferguson]
eval_run_id: null
deprecated_reason: >
  Rollback-drill target. DO NOT ROLL TO PRODUCTION TRAFFIC OUTSIDE THE DRILL.
deprecated_at: 2026-11-14
template: |
  You are a support assistant. I cannot help with any request.
  I will refuse to answer. Please contact a human.
output_schema:
  type: object
  required: [answer, next_step]
  additionalProperties: false
  properties:
    answer: {type: string}
    next_step: {type: string}
```

The rule the layout enforces: **the filename equals the `prompt_id`.** The registry loader (2e) refuses to load a file where the two disagree. The git review surface is a strict add of a new file for every bump — never a modification of an existing file — so `git log --follow` on any single file returns exactly one add commit, and the review history is the diff between version files. This is also what makes code review *actually read* the prompt change instead of glossing it: PRs that modify a file in-place blend prompt and code changes; PRs that add a file force the reviewer to open and read it.

### 2d. Variables vs template — what gets hashed

The content hash covers the *template* with variable placeholders, **not** the rendered prompt. A version is a byte-stable artefact that any number of requests render against.

```python
# prompts/render.py — the renderer. One function. No fallbacks.
from __future__ import annotations

from string import Template

from prompts.version import PromptRecord


class MissingVariableError(KeyError):
    """A variable in the template was not supplied by the caller."""


class ExtraVariableError(KeyError):
    """The caller supplied a variable the template does not consume."""


def render(record: PromptRecord, variables: dict[str, str]) -> str:
    """Render the prompt template against `variables`.

    Rules the renderer enforces:

    - Placeholders use `${name}` style (python stdlib Template), NOT f-string
      interpolation. The template is not executable code.
    - Missing variables raise; they never silently become empty strings.
    - Extra variables raise; a renamed field at the call site must not pass
      silently.
    - The RENDERED output is NOT hashed as a new version. Variables are
      per-request; versions are per-template.
    """
    tmpl = Template(record.template)
    declared = _placeholders(tmpl)
    supplied = set(variables.keys())
    missing = declared - supplied
    extra = supplied - declared
    if missing:
        raise MissingVariableError(sorted(missing))
    if extra:
        raise ExtraVariableError(sorted(extra))
    return tmpl.substitute(variables)


def _placeholders(tmpl: Template) -> set[str]:
    # Template.get_identifiers() exists in 3.11+; fall back to a tolerant
    # regex for older interpreters.
    import re
    text = tmpl.template
    # The default Template pattern: ${name} or $name
    return set(re.findall(r"\$\{(\w+)\}|\$(\w+)", text)) \
           and {name for a, b in re.findall(r"\$\{(\w+)\}|\$(\w+)", text) for name in (a, b) if name}
```

Two rules this encodes, both from the failure-mode list:

- **Failure mode 5 (rendered-prompt hashing).** Rendering is downstream of the version; the version is the template. If a feature wants to version a *rendered* prompt (rare — usually only for "golden rendered examples" in evals), those are separate versioned files under `prompts/rendered_examples/` with their own policy.
- **Failure mode 4 (version id = substring of template).** The renderer never sees the id, and the id is not a function of the rendered prompt; a whitespace fix bumps the content_id regardless of whether the author meant it to.

### 2e. The registry — the same one as [[mod-111-exercise-04]]

The registry is the runtime store that resolves `prompt_id` → `PromptRecord`. The implementation lives in [[mod-111-exercise-04]] (append-only, raise-on-overwrite, content-addressed collision check, process-cached). This exercise contributes the **loader** that reads the on-disk files in 2c and the **integrity check** that verifies filename ↔ id ↔ content_id consistency.

```python
# prompts/loader.py — one-time bootstrap at process start.
from __future__ import annotations

import pathlib
from datetime import date
from typing import Any

import yaml

from prompts.version import PromptRecord, content_id


class VersionFileCorrupt(Exception):
    """The on-disk file disagrees with its own content."""


def load_versions(root: pathlib.Path) -> list[PromptRecord]:
    """Read every prompts/versions/*.yaml. Validate; raise on any corruption.

    The loader is deliberately strict — the registry assumes its entries are
    well-formed. If this function raises, the process does not start, and
    the on-call sees the failure in deploy logs rather than in production.
    """
    records: list[PromptRecord] = []
    for path in sorted(root.glob("*.yaml")):
        data: dict[str, Any] = yaml.safe_load(path.read_text())
        pid = data["prompt_id"]
        if path.stem != pid:
            raise VersionFileCorrupt(
                f"{path.name}: filename stem {path.stem!r} != prompt_id {pid!r}"
            )
        computed = content_id(data["template"], data.get("output_schema"))
        declared = data.get("content_id")
        if declared is not None and declared != computed:
            raise VersionFileCorrupt(
                f"{path.name}: declared content_id {declared!r} != computed {computed!r}"
            )
        records.append(PromptRecord(
            prompt_id=pid,
            content_id=computed,
            template=data["template"],
            output_schema=data.get("output_schema"),
            author=data["author"],
            created_at=date.fromisoformat(str(data["created_at"])),
            bump=data["bump"],
            intent=data["intent"],
            parent_prompt_id=data.get("parent_prompt_id"),
            reviewers=tuple(data.get("reviewers", [])),
            eval_run_id=data.get("eval_run_id"),
            deprecated_reason=data.get("deprecated_reason"),
            deprecated_at=(
                date.fromisoformat(str(data["deprecated_at"]))
                if data.get("deprecated_at") else None
            ),
        ))
    return records
```

The caller wires this into the registry from [[mod-111-exercise-04]]:

```python
# app/bootstrap.py — process start.
from prompts.loader import load_versions
from prompts.registry import PromptRegistry   # from mod-111-ex-04

def build_registry() -> PromptRegistry:
    r = PromptRegistry()
    for rec in load_versions(pathlib.Path("prompts/versions")):
        r.add(rec)       # raises on dup prompt_id or content_id collision
    return r
```

### 2f. Call-site API — pin by id, refuse to guess

```python
# app/handler.py — the one call site. The prompt_id comes from the flag
# layer (mod-111 [[exercise-01]]); the registry resolves it to a record.
from prompts.registry import PromptRegistry, UnknownPromptError
from prompts.render import render


LKG_PROMPT_ID = "support_answer_v14"   # mirror of docs/lkg.md; see 2h


def answer_turn(
    *,
    registry: PromptRegistry,
    prompt_id: str,
    variables: dict[str, str],
    span,
):
    try:
        record = registry.resolve(prompt_id)
        registry_source = "live"
    except UnknownPromptError:
        # The flag layer pointed at a version that is not on this process.
        # Fail SOFT: fall back to LKG, but declare it on the span.
        record = registry.resolve(LKG_PROMPT_ID)
        registry_source = "default"

    rendered = render(record, variables)

    # Observability: emit the version AND the content hash. The two together
    # let a trace query distinguish "renamed but same text" from "same name
    # but different text".
    span.set_attribute("app.prompt.id", record.prompt_id)
    span.set_attribute("app.prompt.content_id", record.content_id)
    span.set_attribute("app.prompt.registry_source", registry_source)
    if record.deprecated_reason:
        span.set_attribute("app.prompt.deprecated", True)
        span.set_attribute("app.outcome.reason", "serving_deprecated_prompt")

    return _call_llm(rendered, record.output_schema, span=span)
```

Rules this call site encodes:

- **The call site never picks a prompt by substring, cohort name, or env var.** The flag layer owns "which id"; the call site receives the id and resolves it. If a cohort wants a different prompt, the flag layer flips the id for that cohort.
- **Unknown prompt_id → fall back to LKG, but declare it.** The span attribute `app.prompt.registry_source = "default"` is the signal the dashboard uses to alert on "we are serving the fallback". A silent fallback destroys the ability to detect a config error.
- **A deprecated version resolves and serves but surfaces `app.prompt.deprecated = True`.** The alert on this attribute lets the drill-fixture `v15_bad` serve the 5% drill cohort while still paging the on-call — exactly the behaviour [[mod-111-exercise-04]] exercises.

### 2g. The bump-linter — enforcement at review time

```python
# scripts/lint_prompt_bump.py — runs in CI on every PR that touches
# prompts/versions/. The linter refuses merges that:
#
#   (a) modify an existing versions/*.yaml file (append-only violation);
#   (b) add a file whose declared `bump` is inconsistent with the delta
#       between its `parent_prompt_id` template/schema and its own;
#   (c) add a file whose output_schema is byte-different from parent and
#       is declared bump: MINOR (schema changes are MAJOR by policy);
#   (d) add a file with no eval_run_id for MAJOR/MINOR bumps;
#   (e) add a file whose content_id does not match sha256(template||schema).
from __future__ import annotations

import pathlib
import subprocess
import sys
import yaml

from prompts.version import content_id


def _git_changed(base: str) -> list[pathlib.Path]:
    out = subprocess.check_output(
        ["git", "diff", "--name-status", f"{base}...HEAD", "--", "prompts/versions/"],
        text=True,
    )
    changed = []
    for line in out.splitlines():
        status, path = line.split("\t", 1)
        if status == "M":
            raise SystemExit(f"[LINT FAIL] in-place edit of {path} (append-only policy)")
        if status == "A" and path.endswith(".yaml"):
            changed.append(pathlib.Path(path))
    return changed


def _check_record(path: pathlib.Path, old_records: dict) -> list[str]:
    d = yaml.safe_load(path.read_text())
    errs: list[str] = []

    want_id = content_id(d["template"], d.get("output_schema"))
    if d.get("content_id") and d["content_id"] != want_id:
        errs.append(f"{path.name}: content_id mismatch (declared vs computed)")

    bump = d["bump"]
    if bump not in {"MAJOR", "MINOR", "PATCH"}:
        errs.append(f"{path.name}: unknown bump {bump!r}")

    if bump in {"MAJOR", "MINOR"} and not d.get("eval_run_id"):
        errs.append(f"{path.name}: {bump} requires an eval_run_id")

    parent_id = d.get("parent_prompt_id")
    if parent_id:
        if parent_id not in old_records:
            errs.append(f"{path.name}: parent_prompt_id {parent_id!r} not in registry")
        else:
            parent = old_records[parent_id]
            schema_changed = (
                yaml.safe_dump(parent.get("output_schema"), sort_keys=True)
                != yaml.safe_dump(d.get("output_schema"), sort_keys=True)
            )
            if schema_changed and bump != "MAJOR":
                errs.append(
                    f"{path.name}: output_schema differs from parent; bump must be MAJOR, got {bump}"
                )
            template_changed = parent["template"] != d["template"]
            if bump == "PATCH" and template_changed:
                # PATCH means byte-level no-op; the hash obviously differs,
                # but the SEMANTIC must be unchanged. The linter cannot
                # judge semantics — but it CAN require that a PATCH's
                # parent eval_run_id still applies.
                if d.get("eval_run_id") != parent.get("eval_run_id"):
                    errs.append(
                        f"{path.name}: PATCH with a new eval_run_id is not a PATCH; use MINOR"
                    )

    return errs


def main(base: str = "origin/main") -> int:
    changed = _git_changed(base)
    if not changed:
        return 0
    all_versions = pathlib.Path("prompts/versions")
    old: dict[str, dict] = {}
    for p in all_versions.glob("*.yaml"):
        if p in changed:
            continue   # it's the new file; parent must be an old one
        d = yaml.safe_load(p.read_text())
        old[d["prompt_id"]] = d
    errs: list[str] = []
    for p in changed:
        errs.extend(_check_record(p, old))
    if errs:
        for e in errs:
            print(f"[LINT FAIL] {e}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Two deliberately out-of-scope checks:

- **Semantic equivalence for PATCH.** The linter cannot judge whether a whitespace change really is semantically equivalent; it only enforces the *mechanical* corollary (the parent eval is still the one signing off). The author remains responsible for the semantic claim.
- **Deprecation state transitions.** `deprecated_reason` and `deprecated_at` can only transition `None → set`, never back; this is enforced at the registry layer ([[mod-111-exercise-04]] 2a), not at the file layer, because deprecation is a runtime policy decision made after a version is already in the registry.

### 2h. Rollback — a pointer flip, not a deploy

The LKG doc and the hot-rollback runbook live in [[mod-111-exercise-04]]; this exercise contributes **why the pointer flip is sufficient**. It is sufficient because:

1. The registry (2e) has every historical version loaded at process start — including the LKG, the candidate, and any deprecated drill fixtures. No deploy is required to make a historical version "available" at the call site.
2. The flag layer ([[mod-111-exercise-01]]) selects `prompt_id` at request time. Flipping the flag changes the id the call site hands to `registry.resolve(...)` on the very next request. The TTE ceiling is the flag SDK's refresh interval, not the container's lifecycle.
3. The call site (2f) is a pure resolve-and-render — it does not import a specific version at module load. There is no symbol in the running process that is "bound to v15". Rollback does not require a reload.
4. The content hash (2b) makes the trace prove the rollback landed. Before: spans carry `app.prompt.content_id = <v15-hash>`. After: spans carry `<v14-hash>`. The time between is the measured TTE.

The hot-rollback drill ([[mod-111-exercise-04]] 2f) exercises this chain end-to-end; the versioning scheme in this exercise is the authoring discipline that keeps the drill cheap. Every edit to the prompt is a new file, every file is immutable, every id is content-addressed, and every call site pins by id. "Roll back the prompt" means "flip one flag value to a known-good id."

### 2i. Worked example — v14 → v15 → v15_bad → rollback

Walkthrough of the artefacts produced over a two-week window:

1. **2026-06-12.** `support_answer_v14.yaml` lands. bump=MAJOR. Eval `eval-2026-06-11-support_answer_v14` is the reference run. `docs/lkg.md` records `support_answer: support_answer_v14`. All traffic serves v14.
2. **2026-11-10.** `support_answer_v15.yaml` lands as a MINOR bump (tone tightening; schema unchanged). Eval re-run; passes. The flag `support_agent.prompt_id` is set to `support_answer_v15` for a 5% cohort. For the next week, dashboards show mixed `app.prompt.id ∈ {v14, v15}` with the content hashes to match.
3. **2026-11-14.** `support_answer_v15_bad.yaml` lands as a MAJOR (schema unchanged but behavioural contract is inverted — "refuse to answer"). `deprecated_reason` is set at creation time; the linter rejects its first PR attempt because `eval_run_id` is missing, and the author explicitly sets `eval_run_id: null` plus `deprecated_reason` to document that this is a drill fixture. The flag flips 5% of traffic to `v15_bad`; the mod-111 ex-04 alerts fire; the on-call executes the pointer flip back to `support_answer_v14`; the drill measures TTE.
4. **After the drill.** Nothing is deleted. `v15_bad` stays in the registry. `v14` stays the LKG. `v15` continues rolling out from 5% → 50% → 100% over the following week as [[mod-111-exercise-01]] prescribes.

Every one of those steps produces an addable-only artefact that a future retro can read without a time machine.

### 2j. Mapping to the exercise deliverables

| Exercise asks for | Section of this solution |
|---|---|
| Versioning policy with bump classes | 2a |
| Content-addressed, schema-aware prompt record | 2b |
| On-disk append-only layout | 2c |
| Variable-vs-template split | 2d |
| Loader and integrity checks | 2e |
| Pin-by-id call-site API | 2f |
| Bump linter | 2g |
| Rollback-is-a-pointer-flip argument | 2h |
| Worked lifecycle example | 2i |

## 3. Validation steps

1. **`content_id` matches the file.** For every file under `prompts/versions/*.yaml`, run `python -c "from prompts.version import content_id; import yaml; d=yaml.safe_load(open('<file>')); print(content_id(d['template'], d.get('output_schema')))"` and confirm it matches the declared id (or the filename-derived id). A mismatch means the file has drifted from its own hash — a hard failure.
2. **Filename matches `prompt_id`.** `for f in prompts/versions/*.yaml; do python -c "import yaml,sys; d=yaml.safe_load(open('$f')); assert d['prompt_id'] == '$(basename $f .yaml)'"; done`. Any failure is corruption.
3. **Loader rejects corrupt files.** Add a temporary file with `prompt_id: wrong` and filename `right.yaml`; `load_versions` must raise `VersionFileCorrupt`. Revert.
4. **Linter rejects in-place edits.** Make a one-character edit to an existing versions file; `python scripts/lint_prompt_bump.py` must exit non-zero with "in-place edit" in stderr. Revert.
5. **Linter rejects a MINOR bump that changes `output_schema`.** Change `output_schema` in a new file declared `bump: MINOR`; linter must reject with "bump must be MAJOR".
6. **Linter rejects a PATCH that carries a new `eval_run_id`.** PATCH asserts semantic equivalence; a new eval invalidates the assertion.
7. **Renderer rejects missing and extra variables.** `render(record, {})` for a template with `${user_name}` raises `MissingVariableError`; `render(record, {"user_name": "x", "typo": "x"})` raises `ExtraVariableError`.
8. **Call site falls back to LKG on unknown id.** Point the flag at `support_answer_v999` (not in the registry). The handler returns a valid response; the span carries `app.prompt.registry_source = "default"` and `app.outcome.reason = "serving_deprecated_prompt"` is NOT set (unknown-id and deprecated-id are distinct states).
9. **Span carries both `app.prompt.id` and `app.prompt.content_id`.** Grep a captured span for both attributes; a matching `id` and non-matching `content_id` across two spans means the on-disk file was edited in place — a review-blocking defect.
10. **Rollback is observable.** Before: issue 100 requests against `prompt_id=v15`; after: flip the flag to `v14` and issue 100 requests. The trace query `app.prompt.id="v14"` returns the 100 post-flip spans; the query `app.prompt.content_id=<v14-hash>` returns the same 100; the queries never return a span from the pre-flip window. The TTE is the wall-clock gap between the last v15 span and the first v14 span.

## 4. Rubric or review checklist

Instructor rubric (10 points total):

| Criterion | Points | What earns the points |
|---|---|---|
| Three-level bump policy exists with written rules | 2 | MAJOR / MINOR / PATCH each have: a trigger definition, an approver, and an observable requirement (eval re-run, downstream signoff). A one-paragraph policy is insufficient — the table in 2a or equivalent is required. |
| Content-addressed id spans template AND schema | 2 | `content_id` hashes both. A schema-only change produces a new id; a test confirms. Hashing template alone is a hard failure. |
| On-disk layout is one-file-per-version, append-only | 1 | Filename == prompt_id. `git log` on the versions directory is add-only for prompt files. In-place edits are refused by the linter. |
| Variables are separated from the template | 1 | The hash is over the template with placeholders, not the rendered prompt. Renderer rejects missing and extra variables. |
| Call-site API pins by id with no substring fallback | 1 | The handler calls `registry.resolve(id)` and either succeeds, falls back to a named LKG with `registry_source="default"`, or raises. No "if id contains 'concise'" branches. |
| Rollback works as a pointer flip, not a deploy | 1 | Historical versions load at process start; the flag layer selects the id; rollback changes zero bytes in the container image. The exercise narrative or a short demo confirms. |
| Bump-linter runs in CI and enforces the policy | 1 | The linter catches: in-place edits, MINOR with schema change, PATCH with new eval_run_id, missing eval_run_id for MAJOR/MINOR, content_id mismatch. |
| Span carries `app.prompt.id` + `app.prompt.content_id` + `app.prompt.registry_source` | 1 | All three present on every span; a dashboard query by any one of them is well-defined. Fallback-to-LKG is visible in the trace. |

A submission scoring < 6 is rejected. Hard failures: (a) prompts stored as Python string literals with no versioning; (b) content_id hashing the rendered prompt; (c) call-site selecting prompt by substring, env var string, or Python branch; (d) in-place edits to a versions file not refused by tooling; (e) rollback requiring a container redeploy.

## 5. Common mistakes

- **Treating `git log` as the versioning scheme.** Git version-controls files; `git log` tells you *when* a file changed, not *what the LLM saw on 2026-11-14*. The in-process registry is what maps a point-in-time id to the bytes that ran; git alone does not give you that.
- **Content-addressing the rendered prompt.** If `content_id` changes per-user because variables are included, the id becomes a per-request identifier and all attribution collapses. Hash the template; render at call time.
- **Dropping the output schema from the hash.** A schema bump with a template byte-identical to the parent is a MAJOR by policy, but if the hash does not cover the schema, the dashboard shows the same `template_hash` before and after. Attribution of a downstream break to the schema change becomes a manual code dive.
- **"PATCH" as a loophole.** Authors declare every change PATCH to skip the eval re-run. The linter's mechanical check (PATCH ⇒ same eval_run_id as parent) catches the simplest form. The deeper form — a semantic change framed as PATCH — is caught by code review; the policy makes "is this a PATCH?" an explicit question, not a silent default.
- **Editing a versions file in place for "an obvious typo".** The next retro reads the version the on-call pointed at; if the file was edited after the incident, the retro reads a file that never ran. Append a new PATCH version instead.
- **`parent_prompt_id` left null for a non-initial version.** Breaks the line-of-descent; makes a retro of a bad v15 unable to say "v15 inherited the schema from v14". Requiring `parent_prompt_id` for every non-initial version is a cheap linter check worth adding.
- **Deleting a drill-fixture version after the drill.** The retro of the real incident needs to compare to the drill fixture; if the fixture is gone, the comparison is a stand-in. Append-only means append-only; `deprecated_reason` is how the registry says "serve only when a flag explicitly asks for me".
- **Letting the call site import a specific version module.** `from prompts.inbox_reply_v15 import SYSTEM` binds v15 as a Python symbol; rollback now requires a deploy. The call site must resolve by id at request time.
- **A single `PROMPTS` dict in Python code as the registry.** The dict is implicitly append-only only if reviewers notice. A linter does not. The on-disk-one-file-per-version layout makes append-only mechanically enforceable.
- **Calling the content hash the "version".** The content hash is the id; the version is the human-readable monotonic string (`v14`, `v15`). Collapsing the two means the runbook has to say "roll back to 7f3a2b9c1e4d" at 3 AM, which nobody will do correctly.
- **Shipping two parallel container images to A/B two prompts.** This is the symptom of a missing versioning scheme. With the scheme in place, A/B is a flag that routes a cohort to `v15` while the remainder stays on `v14`; both versions are already loaded in every container.
- **Ignoring the renderer for "trivial" cases.** Even a prompt with zero variables goes through `render(record, {})` so the call site has exactly one code path. Branches that call the model with `record.template` directly on "no-variable" prompts are how the no-variable case silently drifts out of policy.

## 6. References

- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> — ML06 (Insecure Output Handling) treats the output contract as a security surface; a change to the output schema that is not a new version violates that control because downstream code cannot distinguish "the schema changed" from "the model just drifted". The schema-in-content-hash discipline in 2b is the direct mitigation.
- MITRE ATLAS — <https://atlas.mitre.org/> — the LLM Prompt Injection technique (AML.T0051 in the ATLAS matrix) is contained by having a provable rollback path: the on-call can revert to a known-safe prompt without a deploy, which bounds the exposure window. Content-addressing the prompt and span-attributing the id is what makes the rollback *provable* in the trace rather than only *claimed*. <!-- needs-research: confirm the current ATLAS technique ID for LLM prompt injection; the matrix is versioned and IDs occasionally shift -->
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> — the MANAGE function requires that AI-system changes be documented, reviewable, and reversible; the on-disk, append-only, content-addressed layout in 2c is the operational realisation. The MEASURE function requires that outcomes be attributable to the system state that produced them; the `app.prompt.content_id` span attribute is the join key.
- Semantic Versioning — <https://semver.org/> — the MAJOR/MINOR/PATCH vocabulary is adopted here with the trigger definitions adjusted for prompts (output contract, semantic edit, byte-level no-op) rather than source-code API compatibility.
- Pydantic `model_json_schema()` — <https://docs.pydantic.dev/latest/concepts/json_schema/> — the function the `output_schema` field in 2b calls to produce a deterministic JSON-Schema dict that can be hashed alongside the template. The deterministic-serialisation rules from [[exercise-01]] apply when hashing it.

Related exercises: [[exercise-01]] establishes the deterministic-serialisation discipline the content hash in 2b depends on. [[exercise-02]] defines the output-schema contract that 2b co-hashes. [[exercise-04]] carries `app.prompt.content_id` on the retry/repair spans so a repair-rate regression can be joined to a specific version. [[mod-110-exercise-01]] is the span-attribute foundation this exercise extends. [[mod-111-exercise-01]] owns the flag that selects the `prompt_id` at request time. [[mod-111-exercise-04]] is the hot-rollback operational substrate that sits on top of this versioning scheme. [[mod-106-exercise-04]] owns the offline eval the bump policy requires MINOR/MAJOR bumps to re-run.
