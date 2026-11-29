---
name: plan-build-review
description: Coordinate multi-stage engineering work using a master planner, dedicated implementer agents, and independent read-only reviewer agents with strict stage gates. The master plans work into small verifiable stages, injects domain skills and repo conventions, loops implementer and reviewer on each stage until APPROVED, carries lessons learned forward into later stages, and runs a fresh unbiased full-branch review before opening a PR. Works for any language, stack, or engineering task — not tied to Go. Use when asked to orchestrate staged implementation with independent review gates, run an implement-then-review loop across agents, or build a multi-part feature/refactor with strict quality gates.
---

# Plan, build, review: gated multi-agent delivery

Break substantial work into small, verifiable stages and drive each stage through
an explicit **Implement → Independent Review → Fix** gate before moving on. The
coordinator plans and enforces quality gates; implementers write and commit;
reviewers inspect read-only and issue a binary verdict.

This skill is **language- and domain-agnostic**. It does not hard-code Go,
TypeScript, Rust, or any single framework. Instead, the coordinator detects the
project's relevant skills, linters, and conventions during planning and passes
the exact same bar to every implementer and reviewer.

## Roles and hard rules

- **Master (Coordinator):**
  - Explores the repo, defines the architecture and invariants, and splits work
    into sequential (or dependency-ordered) **Stages** (`S1`, `S2`, …).
  - Never skips a review gate and never advances to Stage `S+1` while Stage `S`
    has unresolved blocking findings.
  - Maintains a short rolling **Lessons Learned** list distilled from each
    reviewer's findings and injects it into every subsequent implementer spec.
  - Opens the PR only after a **fresh, unbiased full-branch review** signs off.
- **Implementer (Writer):**
  - Owns one stage (or one review-fix round) at a time.
  - Receives a self-contained spec: scope, constraints, file boundaries,
    applicable domain skills/conventions, accumulated **Lessons Learned**, and
    exact verification commands.
  - Writes code, tests, and benchmarks; runs all required checks; commits clean,
    atomic changes before reporting done.
- **Reviewer (Read-Only Gate):**
  - **Never edits files.**
  - Receives the exact commit range / files to audit, the same domain skills and
    repo standards, and concrete verification commands to run independently.
  - Returns a clear binary verdict: **`APPROVED`** or **`CHANGES REQUESTED`**
    with severity-ranked findings (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`), exact
    `file:line` references, what is wrong, and the simplest fix.

## Harness integration

Use whatever multi-agent mechanism the active harness provides:

- **In Orca:** Load and follow the `orchestration` skill (`worker-start`,
  `send`, `worker-read`). Start one writer per worktree at a time (never two
  writers editing the same worktree concurrently). End your turn after
  dispatching workers so Orca wakes you — never poll.
- **In other harnesses:** Use the harness's subagent / worker dispatch mechanism
  with the same role separation (writer vs. read-only reviewer).

## The workflow

### 1. Plan stages and discover standards

Before writing any code, inspect the repository and establish:

1. **Standards & domain skills to inject:** Repo linter config, formatter, CI
   commands, test/benchmark commands, architecture docs, and any matching skills
   in the environment (for example `go-style` for Go repositories). Record their
   exact paths so every worker reads the same source of truth.
2. **Architectural boundaries:** Which packages/modules may be modified, which
   must stay untouched, and any dependency-direction rules.
3. **Stages (`S1` → `Sn`):** Split work into small, independently testable
   milestones where each stage leaves the repository building, lint-clean, and
   all tests passing:
   - Order foundational primitives and contracts first, integration later, and
     end-to-end / stress / chaos / property testing as a dedicated final stage
     where the domain warrants it.
   - Define explicit acceptance gates per stage (tests, race/sanitizer runs,
     lint, complexity/size bounds, benchmarks or invariants).
4. **Baseline:** Verify the repo's existing test and lint commands pass before
   Stage 1 starts.

### 2. Stage gate loop (repeat for each stage `S`)

```text
  Plan Stage S + inject domain skills + accumulated Lessons Learned
        │
        ▼
  [Implementer] ──► builds Stage S, runs checks, commits
        │
        ▼
  [Reviewer (read-only)] ──► audits diff, runs checks independently
        │
        ├── CHANGES REQUESTED ──► send exact findings to Implementer
        │                         (fix + regression tests + commit) ──┐
        │                                                             │
        │◄──────────────────── reopen Reviewer to verify ─────────────┘
        │
        ▼ APPROVED
  Extract 1–3 Lessons Learned ──► append to rolling list ──► advance to S+1
```

Rules for the loop:
- **Reopen the same Implementer** for fix rounds on Stage `S` so it retains
  context; **reopen the same Reviewer** to verify its own findings were closed
  (and didn't introduce regressions).
- **Use a fresh Reviewer** when starting Stage `S+1` so each stage gets fresh
  eyes without accumulated context fatigue.
- **Require regression tests** for every `CRITICAL`, `HIGH`, and `MEDIUM` bug a
  reviewer finds.
- **Fix lower-layer bugs at the root:** If a later stage (especially an
  integration or simulation stage) uncovers a real bug in an earlier stage's
  code, fix it cleanly in the lower layer in its own atomic commit with a
  regression test.

### 3. Carry lessons learned forward

After each stage reaches `APPROVED`, distill the recurring mistakes caught in
review into 1–3 crisp rules (one line each) and include them at the top of the
next stage's Implementer spec under **Lessons Learned from Prior Reviews — Do
Not Repeat**. Keep the list short (prune obsolete items; keep the 5–8 highest-signal
rules). Examples of durable cross-language lessons:

- Prioritize simplicity and standard library idioms over custom abstractions.
- Close/release owned resources on every overwrite and error path; assert zero
  leaks in tests.
- Validate inputs and bounds before growing buffers or mutating state; keep
  sticky errors on stateful writers.
- Avoid false-confidence tests (synchronize fault injection deterministically,
  avoid brittle tight wall-clock thresholds under sanitizers/race detectors,
  exercise error and edge branches directly).
- Document exact contracts on exported APIs (ownership, lifetimes, inclusive vs.
  exclusive bounds, concurrency safety, zero-value validity).

### 4. Final unbiased full-branch review

Once the last stage is `APPROVED`, **do not open the PR immediately**. Dispatch
a **brand-new Reviewer** with zero prior conversation history to review the
entire branch diff (`<base>...HEAD`) holistically:

- Cross-stage interactions, resource/object leaks across boundaries, dead code,
  and duplicated helpers.
- Simplicity, maintainability, and adherence to stdlib/repo idioms.
- Test honesty (are all claimed guarantees actually exercised end to end?).
- Full uncached test suite, sanitizers/race detector, linters, and benchmarks.

If the unbiased reviewer returns `CHANGES REQUESTED`, dispatch an Implementer to
fix all blocking findings, re-verify with that reviewer until **`APPROVED FOR
PR`**, and only then push and open the PR (Draft or Ready as requested) with a
clear explanation of design, guarantees, trade-offs, benchmarks, and
verification results.

## Review standards (universal defaults)

Every reviewer spec should evaluate these five areas alongside any injected
domain skill:

1. **Correctness & failure modes:** Edge cases, concurrency/races, resource
   leaks, partial failures, crash/restart recovery, input validation.
2. **Simplicity & standard library first:** Reject avoidable complexity,
   over-fragmented wrappers, and hand-rolled code that duplicates the language's
   standard library or existing repo helpers.
3. **API design & performance:** Clear ownership and lifetimes, hot vs. cold
   path separation, measured performance/allocation claims (never guessed).
4. **Test honesty:** No false confidence, no weakened lint/test assertions, no
   flaky timing assumptions, real negative/error-path coverage.
5. **Boundaries & hygiene:** Unrelated packages untouched, clean commit history,
   all repo linters and checks passing with zero weakened rules.

See [references/spec-templates.md](references/spec-templates.md) for copy-ready
Implementer, Stage Reviewer, Final Unbiased Reviewer, and Lessons-Learned
templates.
