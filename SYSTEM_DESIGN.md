# Issue-to-PR: System Design Document

## 1. What Is This?

A web application where a user pastes a GitHub issue URL and the system autonomously:
1. Understands the issue
2. Clones the repo
3. Generates a code fix using a configurable LLM
4. Runs the repo's test suite
5. Iterates until tests pass
6. Opens a pull request

The user watches progress in real-time and can intervene at any stage.

---

## 2. User Flow

```
User pastes GitHub issue URL
        |
        v
System fetches issue + repo metadata
        |
        v
Feasibility check: is issue clear? repo supported? tests exist?
        |
        v
User reviews context, picks model, sets constraints
        |
        v
User clicks "Generate PR"
        |
        v
  +-------------------------------------------------------------+
  |              BACKEND PIPELINE (async)                        |
  |                                                              |
  |  1. Clone repo, install deps                                 |
  |  2. CAPTURE BASELINE (build, typecheck, lint, tests)         |
  |  3. Deep codebase analysis (targeted, not raw dump)          |
  |  4. LLM generates PLAN (no code yet)                         |
  |  5. Validate plan (do referenced files exist? scope ok?)     |
  |  6. LLM generates CODE (guided by validated plan)            |
  |  7. VERIFICATION GATE:                                       |
  |     build ✓ → typecheck ✓ → lint ✓ → tests ✓                |
  |     (compared against baseline — only regressions fail)      |
  |  8. If gate fails → smart retry (up to N attempts):          |
  |     attempt 2: targeted fix with error context               |
  |     attempt 3: fresh approach, different strategy            |
  |     attempt 4: model escalation (if available)               |
  |  9. Diff sanity check (scope, size, secrets, debug code)     |
  | 10. Push branch + open PR (or draft if not fully passing)    |
  +-------------------------------------------------------------+
        |
        v
User sees PR link with verification report
  "Build ✓ | Types ✓ | Lint ✓ | Tests ✓ (47/47)"
```

---

## 3. Core Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      FRONTEND (Next.js)                 │
│                                                         │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────┐ │
│  │  Issue    │  │  Live Run    │  │  History /        │ │
│  │  Input    │  │  Dashboard   │  │  Past Runs        │ │
│  │  Page     │  │  (SSE/WS)   │  │                   │ │
│  └──────────┘  └──────────────┘  └───────────────────┘ │
└────────────────────────┬────────────────────────────────┘
                         │ REST + WebSocket
                         v
┌─────────────────────────────────────────────────────────┐
│                    API SERVER (Hono)                     │
│                                                         │
│  /api/issues/parse      - fetch & parse issue           │
│  /api/runs/create       - kick off a pipeline run       │
│  /api/runs/{id}/status  - poll or SSE stream            │
│  /api/runs/{id}/cancel  - abort a run                   │
│  /api/settings          - model config, GitHub token    │
│  /api/auth/github       - OAuth flow                    │
│                                                         │
└────────────────────────┬────────────────────────────────┘
                         │
          ┌──────────────┴──────────────┐
          v                              v
   ┌──────────────┐            ┌──────────────┐
   │   Database   │            │  Task Runner │
   │  (SQLite +   │            │ (in-process, │
   │   Drizzle)   │            │  upgradable  │
   │              │            │  to BullMQ)  │
   └──────────────┘            └──────┬───────┘
          │
          v
┌────────────────────────────────────────────────────────────────┐
│                     PIPELINE WORKER                            │
│                                                                │
│  ┌────────┐  ┌──────────┐  ┌──────────┐  ┌────────────────┐   │
│  │ Clone  │→ │ Baseline │→ │  Deep    │→ │ Plan (LLM #1) │   │
│  │ + Deps │  │ Snapshot │  │ Analysis │  │ (no code yet)  │   │
│  └────────┘  └──────────┘  └──────────┘  └───────┬────────┘   │
│                                                   │            │
│              ┌────────────────────────────────────┐│            │
│              │         RETRY LOOP (max N)         ││            │
│              │                                    ▼│            │
│              │  ┌──────────┐  ┌────────────────┐  │            │
│              │  │ Code Gen │→ │ Verification   │  │            │
│              │  │ (LLM #2) │  │ Gate           │  │            │
│              │  └──────────┘  │ build→type→    │  │            │
│              │       ▲        │ lint→test      │  │            │
│              │       │        │ (vs baseline)  │  │            │
│              │       │        └───────┬────────┘  │            │
│              │       │         fail?  │  pass?    │            │
│              │       └───────────────┘   │        │            │
│              └───────────────────────────│────────┘            │
│                                          ▼                     │
│              ┌──────────────┐  ┌─────────────────┐             │
│              │ Diff Sanity  │→ │  Push + Open PR │             │
│              │ Check        │  │                 │             │
│              └──────────────┘  └─────────────────┘             │
│                                                                │
│  Uses: Sandbox, GitHub API, LLM Provider                       │
└────────────────────────────────────────────────────────────────┘
```

---

## 4. Pipeline Stages (Detail)

The pipeline is designed around one principle: **the LLM is the least reliable part of the system.** Every other layer exists to catch its mistakes, give it better information, and prevent bad code from ever reaching a PR.

### Stage 1: Issue Parsing, Feasibility Check & Cost Estimate

- Input: GitHub issue URL (e.g., `https://github.com/owner/repo/issues/42`)
- Extract: `owner`, `repo`, `issue_number`
- Fetch via GitHub API (with retry-with-backoff — see rate limit strategy in §9):
  - Issue title, body, labels, comments (including maintainer clarifications)
  - Repo language(s), default branch, file tree, repo size
- **Feasibility gate**: Before spending compute, quick-check:
  - Is the issue clearly described enough? (LLM classifies: clear / ambiguous / not-a-bug)
  - Is the repo too large (>500MB)? Warn user.
  - Is the issue already closed or has an open PR? Abort early.
  - Does the repo have a detectable test suite? If not → flag as "low-confidence mode" (see §4 Stage 6).
  - **Duplicate check**: is there already an active run for this (repo, issue_number)? Block or warn.
- **Cost estimate** (shown to user before they click "Generate PR"):
  - Estimated context size based on repo file count + issue length
  - Estimated cost per attempt for the selected model (token count × price)
  - Estimated total cost for max attempts
  - "This run will use approximately $0.12–$0.45 with Claude Sonnet (3 attempts)"
  - If model escalation is enabled, show the escalation cost separately: "+$1.20 if escalation triggers"
- Output: structured `IssueContext` object + feasibility report + cost estimate shown to user

### Stage 2: Repo Clone & Baseline Snapshot

**Clone strategy:**
- Clone with `--depth=20` (not `--depth=1`) — we need some commit history for Stage 3's pattern analysis, and for clean push-to-fork support
- Each run gets its own directory: `/workspaces/{run_id}/`
- **Unique branch names**: `issue-to-pr/{issue_number}-{short_slug}-{run_id_short}` — prevents collision if same issue is run twice
- **Workspace size limit**: 2GB max per workspace. If clone + deps exceed this, abort and tell the user.
- **Workspace pool**: max 10 concurrent workspaces (configurable). Oldest completed workspaces are evicted first. Failed/cancelled runs are cleaned up immediately.

**Dependency installation (with failure handling):**
- Detect package manager and install dependencies
- **If install fails** (missing native deps, version conflicts, etc.):
  - Log the full error output
  - Classify the failure: `missing_system_dep` | `version_conflict` | `network_error` | `unknown`
  - For `network_error`: retry once
  - For others: abort the run with a clear message ("Could not install dependencies: {error}. This repo may require system-level packages that our sandbox doesn't support.")
  - Do NOT proceed to baseline or LLM stages with a broken install

**Baseline capture (with caching):**

The baseline is the ground truth. We compare against it at every step.

- **Baseline cache**: keyed on `(repo_url, branch, head_commit_sha)`. If a previous run already captured a baseline for this exact state, reuse it. This avoids the 5-60 minute cost of re-running the full test suite.
- If no cached baseline exists, capture fresh:
  - Run build → store `baseline_build_results`
  - Run type checker (if applicable) → store `baseline_typecheck_results`
  - Run linter → store `baseline_lint_results`
  - Run test suite → store `baseline_test_results`
  - **Baseline timeout**: 15 min total for all checks. If exceeded, abort and suggest the user configure a scoped test command.
- Record which tests pass, fail, and are skipped.
- **Flaky test detection**: run the test suite **twice** during baseline capture. Any test that flips (pass→fail or fail→pass) is marked as flaky and excluded from regression detection. This doubles baseline time but prevents false positives during verification. (Can be disabled via config for faster runs.)
- **If baseline tests already fail**: record which ones. Those are not our fault — we only care about regressions from our changes.
- **If no test suite detected**: record baseline as `{ tests: null }`. Pipeline continues in "low-confidence mode" (see Stage 6).

### Stage 3: Deep Codebase Analysis (Before LLM Touches Anything)

This is where we **front-load understanding** so the LLM gets the best possible context. Don't just dump the file tree — do targeted analysis:

1. **Keyword search**: grep the codebase for terms from the issue title/body/error messages
2. **Stack trace parsing**: if the issue has a stack trace, extract file paths + line numbers → read those files
3. **Dependency graph**: for the files identified, find what imports them and what they import (1 level deep)
4. **Test file mapping**: for each relevant source file, find its corresponding test file (convention-based: `foo.ts` → `foo.test.ts`, `foo_test.go`, etc.)
5. **Existing patterns**: use the 20-commit history from our clone to see how recent changes to these files were structured (naming, style, test approach)
6. **Repo conventions**: extract from README, CONTRIBUTING.md, .editorconfig, eslint/prettier configs, CI config

**Context window budget management:**

The output of this stage feeds directly into the LLM. We must stay within the model's context window with room for the response.

```
Available budget = model_max_context - system_prompt - issue_context - response_reserve
                 = e.g. 200K - 2K - 3K - 16K = ~179K tokens (Claude Sonnet)
                 = e.g. 8K - 2K - 3K - 2K = ~1K tokens (Ollama small model)
```

- **Rank files by relevance** (keyword hits, stack trace matches, import proximity to affected code)
- **Fill context greedily**: add files in rank order until budget is exhausted
- **Truncate large files**: if a file is >500 lines, include only the relevant functions/sections (identified by keyword/line-number matches), with surrounding context
- **Multi-language repos**: detect the primary language from the issue context (e.g., issue mentions a Python error → focus on `.py` files), but include related config/build files from other languages if relevant
- **Budget warning**: if budget is so tight that <3 relevant files fit (small-context models like Ollama), warn the user that results may be low quality

Output: a `CodebaseContext` object with ranked relevant files (within budget), their contents, their tests, and conventions. This is what the LLM sees — not a raw file dump.

### Stage 4: Plan Generation (LLM Call #1 — Plan Only, No Code)

**Do not ask the LLM to write code yet.** First, ask it to produce a plan. This is primarily a **prompt engineering technique** — by forcing the LLM to think through the approach before writing code, we get significantly better code generation in Stage 5. It also gives us a chance to catch hallucinated file paths early.

- Input: `IssueContext` + `CodebaseContext`
- Prompt: "Analyze this issue and the relevant code. Produce a step-by-step plan of what files to change and why. Do NOT write code yet."
- Output: structured plan with:
  - Files to modify (with rationale)
  - Files to create (if any)
  - Expected test changes
  - Risk assessment (what could break)

**Plan validation (deterministic, no LLM):**
- Do all referenced files actually exist in the repo? If not, run a fuzzy filename search and re-prompt: "file X doesn't exist, did you mean Y?"
- Are the planned changes scoped reasonably? (flag if >10 files — likely hallucinating)
- Does the plan mention modifying test files? (good sign — it's thinking about testing)
- **Max 2 re-prompts** for plan validation. If still failing after 2 corrections, skip the plan and go straight to code generation with the raw context (degraded mode).

**When to skip the plan step:**
- The issue is trivial (single file, <50 lines of relevant code, clear fix)
- The model's context window is small (<16K tokens) — save the budget for code
- User configures `skip_plan: true` for speed
In these cases, go directly to Stage 5 with the raw context. The plan adds one LLM round-trip (~5-15s + tokens) so skipping it is a valid tradeoff for simple issues.

### Stage 5: Code Generation (LLM Call #2 — Guided by Plan)

Now the LLM writes code, but constrained by its own validated plan:

- Input: the validated plan (or raw context if plan was skipped) + relevant source files + repo conventions
- Prompt includes:
  - The plan it just produced (if available)
  - Explicit instruction: "Follow your plan exactly. Produce search/replace blocks for each file."
  - The repo's coding style (indentation, naming conventions, etc.)
  - "Do NOT modify files not in your plan without explaining why."
- **Output format strategy** (varies by provider capability):
  - Claude/GPT: use structured output / tool use to get parseable edit blocks
  - Ollama/weaker models: use a rigid XML-like format with clear delimiters, and a more lenient parser
  - All providers: request search/replace blocks as the primary format, with unified diff as fallback

**LLM output parsing (robust, with fallbacks):**

LLMs are unreliable at following output formats. The parser must handle malformed output gracefully:

```
1. Try to parse as structured edit blocks (search/replace)
2. If that fails → try to parse as unified diff
3. If that fails → try to extract code blocks from markdown and infer file paths
4. If that fails → count as a "parse failure" (different from "code didn't pass tests")
   → re-prompt once with: "Your output couldn't be parsed. Use EXACTLY this format: ..."
   → if second parse fails → count as a failed attempt, move to next retry strategy
```

**Edit application (with fuzzy matching):**

This is the most fragile step. LLMs get whitespace, indentation, and surrounding context wrong ~30-40% of the time. Defense in depth:

```
For each edit block:
  1. Try exact match (search string found verbatim in file)
  2. If no exact match → try whitespace-normalized match (collapse spaces/tabs, trim lines)
  3. If still no match → try fuzzy match (find the most similar region in the file using
     Levenshtein distance, accept if similarity > 90%)
  4. If still no match → try line-number hint (if the LLM provided line numbers, look there)
  5. If all fail → mark this edit as "unapplied"
```

- **Edit success threshold**: if >50% of edits for a file fail to apply, skip that file entirely and log a warning. If >50% of *all* edits across all files fail, the entire attempt is broken — skip directly to next retry strategy instead of running verification on garbage.
- After all edits applied: `git add -A && git stash` to snapshot the workspace. We can roll back to this point or to clean baseline.
- **New file creation**: when the LLM produces a new file, validate that the target directory exists and the filename is sane (no path traversal, no overwriting existing files unless planned).

### Stage 6: Multi-Layer Verification Gate

This is the core reliability mechanism. **Four checks, run sequentially with short-circuit on failure.** If build fails, there's no point running tests — stop early, save time, give the retry loop specific error context.

```
┌─────────────────────────────────────────────────────────────┐
│                 VERIFICATION GATE (sequential)               │
│                                                              │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌────────────┐
│  │  1. BUILD │──✓──│  2. TYPE  │──✓──│  3. LINT │──✓──│  4. TEST   │
│  │  CHECK   │     │  CHECK    │     │  CHECK   │     │  SUITE     │
│  └────┬─────┘     └────┬─────┘     └────┬─────┘     └─────┬──────┘
│       │✗                │✗               │✗                │✗
│       v                 v                v                 v
│  ┌─────────────────────────────────────────────────────────┐
│  │  SHORT-CIRCUIT: stop here, report what failed,          │
│  │  skip remaining checks, go to retry loop                │
│  └─────────────────────────────────────────────────────────┘
│                                                              │
│  All results compared against BASELINE — only regressions    │
│  from our changes count as failures.                         │
└─────────────────────────────────────────────────────────────┘
```

**Check 1 — Build**: `npm run build` / `cargo build` / `go build` / etc.
- PASS: build succeeds (or baseline build also failed with the same errors)
- FAIL: new build errors that didn't exist in baseline → **STOP, skip checks 2-4**

**Check 2 — Type check** (if applicable): `tsc --noEmit` / `mypy` / etc.
- PASS: no new type errors
- FAIL: new type errors introduced → **STOP, skip checks 3-4**
- SKIP: if language has no type checker, or baseline had no typecheck command

**Check 3 — Lint**: `eslint` / `ruff` / `clippy` / etc.
- PASS: no new lint errors (warnings OK if baseline had warnings)
- FAIL: new lint errors introduced → **STOP, skip check 4**
- SKIP: if no linter detected

**Check 4 — Test suite**: `npm test` / `pytest` / `cargo test` / etc.
- PASS: all previously-passing tests still pass. No regressions.
- FAIL: a test that passed in baseline now fails
- SKIP: if no test suite detected (see low-confidence mode below)

**Regression detection logic:**
```typescript
function detectRegressions(baseline: Baseline, current: TestResults): RegressionReport {
  const regressions = current.failures.filter(fail =>
    baseline.passingTests.includes(fail.testName)     // was passing, now failing
    && !baseline.flakyTests.includes(fail.testName)    // not a known flaky test
  );
  const newFailures = current.failures.filter(fail =>
    !baseline.allTests.includes(fail.testName)         // test didn't exist before
  );
  return {
    regressions,     // BLOCKS the gate
    newFailures,     // FLAGGED but does not block (LLM may have written a new test)
    flakyIgnored: current.failures.filter(f => baseline.flakyTests.includes(f.testName)),
  };
}
// Tests that failed in baseline AND still fail → NOT our problem, ignore.
// Tests that were skipped → ignore.
// Flaky tests (identified in Stage 2) → ignore, logged for transparency.
```

**Low-confidence mode (repos without tests):**

If no test suite was detected in Stage 2, the gate runs only checks 1-3 (build, typecheck, lint). The PR is **always opened as a draft** with a warning:

```
⚠️ Low-confidence mode: no test suite detected in this repository.
This PR passed build and lint checks but has NOT been verified by tests.
Please review carefully before merging.
```

This is an honest signal to the reviewer rather than false confidence.

### Stage 7: Fix-Iterate Loop (Smart Retry, Not Blind Retry)

If the verification gate fails, we don't just say "try again." Each retry gets **progressively more information** and uses a different strategy. The key insight: targeted fixes work for small errors (1-2 test regressions), but if the approach is fundamentally wrong, we need a fresh start.

```
Attempt 1 (fresh generation):
  LLM gets: issue + code context + plan
  → generate code → verify

Attempt 2 (targeted fix):
  IF gate failed at build/typecheck (early short-circuit):
    → "Your code has these compilation errors: [errors]. Fix them."
  IF gate failed at tests (late failure, close to working):
    → "Your changes caused these specific test regressions: [test names + output].
       Fix only these issues without breaking what's working."
  → apply fixes on top of attempt 1's changes → verify
  (Note: this is the ONLY attempt that patches — all others start fresh)

Attempt 3 (fresh approach):
  → roll back to clean baseline
  LLM gets: issue + code context PLUS:
  - "Previous approach: [summary of attempt 1's plan]"
  - "It failed because: [summary of failures across attempts 1-2]"
  - "Try a fundamentally different approach. Do NOT repeat the same strategy."
  → generate completely new plan → new code → verify

Attempt 4 (model escalation — requires explicit user opt-in):
  ONLY if user enabled `allow_model_escalation: true` in run config.
  This was shown in the cost estimate (Stage 1) before the run started.
  → re-run the entire pipeline with the stronger model
  → this is a fresh start, not a fix attempt

Attempt 5 (give up gracefully):
  → pick the "best attempt" (most checks passed, fewest regressions)
  → open a DRAFT PR with that attempt
  → PR body includes: what was tried, what failed, diagnostic info per attempt
  → user can take it from there
```

**Best attempt selection** (for graceful failure):
```typescript
function pickBestAttempt(attempts: Attempt[]): Attempt {
  return attempts.sort((a, b) => {
    // Prefer: passed more gate checks (build > type > lint > test)
    const aScore = [a.build_ok, a.typecheck_ok, a.lint_ok].filter(Boolean).length;
    const bScore = [b.build_ok, b.typecheck_ok, b.lint_ok].filter(Boolean).length;
    if (aScore !== bScore) return bScore - aScore;
    // Tiebreak: fewer test regressions
    return a.regressions.length - b.regressions.length;
  })[0];
}
```

**Between each attempt (except attempt 2):**
- Roll back workspace to clean baseline (`git checkout . && git clean -fd`)
- Never accumulate bad changes from prior attempts
- Log everything for debugging
- Track token usage per attempt for cost reporting

### Stage 8: Diff Sanity Check (Deterministic, Post-LLM)

Before pushing, run final deterministic checks on the diff itself:

- **Scope check**: diff touches only files related to the issue. Flag if unrelated files changed.
- **Size check**: diff is reasonable size (<500 lines for a bug fix, <2000 for a feature). Flag if suspiciously large.
- **No secrets**: scan diff for API keys, tokens, passwords (regex patterns).
- **No debug artifacts**: scan for `console.log`, `debugger`, `TODO: remove`, `FIXME` that weren't in baseline.
- **File integrity**: no binary files modified, no files deleted that are imported elsewhere.
- **Whitespace-only changes**: flag files where the only changes are whitespace/formatting (likely LLM noise).

Any flags → log a warning in the run. Critical flags (secrets, unrelated files) → block the push.

### Stage 9: Push & PR Creation

Only reached if the verification gate passed (or max attempts exhausted → draft PR):

- Commit with descriptive message referencing the issue
- Push branch to user's fork (or repo if write access)
- Open PR via GitHub API:
  - Title: `Fix #{issue_number}: {issue_title}`
  - Body includes:
    - Summary of changes (generated by LLM, reviewed by diff sanity check)
    - Link to issue
    - Verification report: "Build ✓ | Types ✓ | Lint ✓ | Tests ✓ (47/47 passing)"
    - Number of attempts taken
    - `🤖 Generated by Issue-to-PR` badge
  - If all checks passed: open as **ready for review**
  - If tests didn't fully pass: open as **draft** with failure details

---

## 5. Data Model

```
User
  id              UUID
  github_token    encrypted string   -- OAuth token
  default_model   string             -- e.g. "claude-sonnet-4-6"
  created_at      timestamp

Run
  id              UUID
  user_id         FK -> User
  issue_url       string
  repo_owner      string
  repo_name       string
  issue_number    int
  model           string             -- model used for this run
  status          enum(queued, cloning, baselining, analyzing,
                       planning, generating, verifying,
                       retrying, pushing, completed,
                       failed, cancelled)
  current_attempt int
  max_attempts    int
  pr_url          string (nullable)
  pr_is_draft     boolean
  error_message   text (nullable)
  created_at      timestamp
  completed_at    timestamp (nullable)

Baseline                             -- captured BEFORE any LLM changes
  id              UUID
  run_id          FK -> Run
  cache_key       string             -- "(repo_url, branch, commit_sha)" for cache lookup
  build_ok        boolean
  typecheck_ok    boolean
  lint_ok         boolean
  tests_total     int
  tests_passing   int
  tests_failing   int                -- pre-existing failures (not our fault)
  tests_skipped   int
  failing_tests   JSON               -- list of test names that already fail
  flaky_tests     JSON               -- tests that flipped between 2 baseline runs
  has_test_suite  boolean            -- false = low-confidence mode
  raw_output      text               -- full test output for reference
  cached          boolean            -- true if reused from a prior run
  created_at      timestamp

Attempt                              -- one per retry iteration
  id              UUID
  run_id          FK -> Run
  attempt_number  int
  strategy        enum(fresh, targeted_fix, new_approach, model_escalation)
  model_used      string
  plan            JSON (nullable)    -- the plan LLM produced (null if plan was skipped)
  diff            text               -- the unified diff generated
  edits_total     int                -- how many edit blocks the LLM produced
  edits_applied   int                -- how many applied successfully (exact + fuzzy)
  edits_failed    int                -- how many couldn't be applied at all
  build_ok        boolean
  typecheck_ok    boolean
  lint_ok         boolean
  tests_total     int
  tests_passing   int
  regressions     JSON               -- tests that passed in baseline but fail now
  new_failures    JSON               -- tests that didn't exist in baseline
  flaky_ignored   JSON               -- regressions that were actually flaky tests
  sanity_warnings JSON               -- diff sanity check warnings
  gate_stopped_at enum(build, typecheck, lint, tests, passed) -- where the gate short-circuited
  passed_gate     boolean            -- did this attempt pass the verification gate?
  error_summary   text (nullable)
  tokens_used     int                -- total tokens consumed this attempt
  cost_usd        float              -- estimated cost in USD
  created_at      timestamp
  duration_ms     int

RunLog
  id              UUID
  run_id          FK -> Run
  attempt_number  int (nullable)     -- which attempt this belongs to
  stage           string
  message         text
  timestamp       timestamp
  level           enum(info, warn, error, debug)
```

---

## 6. Tech Stack

Everything below is **free and open-source**. Every major component sits behind a TypeScript interface so you can swap implementations without touching the rest of the codebase.

| Layer          | Choice                  | Cost   | Swap to                          | Why                                             |
|----------------|-------------------------|--------|----------------------------------|-------------------------------------------------|
| Frontend       | Next.js (App Router)    | Free   | Remix, SvelteKit                 | SSR, good DX, easy deployment                   |
| UI             | Tailwind + shadcn/ui    | Free   | Any component lib                | Fast to build, clean look                       |
| API Server     | Hono (TypeScript)       | Free   | Fastify, Express                 | Lightweight, fast, built-in SSE, runs on Node/Bun |
| Database       | SQLite + Drizzle ORM    | Free   | PostgreSQL, Turso (same Drizzle schema) | Zero setup, single file, no server needed |
| Task Queue     | In-process (EventEmitter) | Free | BullMQ + Redis when you need scale | No Redis dependency to start; upgrade path is clear |
| Realtime       | Server-Sent Events      | Free   | WebSocket, Socket.io             | Simpler than WS for one-way status stream       |
| Sandboxing     | Child process (dev), Docker (prod) | Free | Firecracker, gVisor    | No Docker needed for local dev; add it when deploying |
| LLM Interface  | Custom `LLMProvider` interface | Free | Any SDK | Thin wrapper — 1 file to implement per provider |
| GitHub Client  | Octokit                 | Free   | Simple fetch wrapper             | Official GitHub SDK, typed                      |
| Auth           | GitHub OAuth (direct)   | Free   | NextAuth, Lucia                  | Simple, no auth library dependency              |
| Validation     | Zod                     | Free   | Valibot, ArkType                 | Shared schemas between frontend + backend       |
| Deployment     | Local / Docker Compose  | Free   | Fly.io (free tier), Railway      | No cloud cost during development                |

---

## 7. Pluggable Interface Design

The system is built around **TypeScript interfaces** so every major component can be swapped by implementing a single file. No deep rewiring needed.

```typescript
// --- LLM Provider ---
// To add a new model: implement this interface in a new file, register it in the provider map.
// The pipeline calls generatePlan() first, then generateCode() — two separate calls.
interface LLMProvider {
  generatePlan(context: PlanContext): Promise<string>;        // plan only, no code
  generateCode(plan: ValidatedPlan, context: CodeContext): Promise<EditBlock[]>;  // structured edits
  fixCode(errors: VerificationError[], context: FixContext): Promise<EditBlock[]>;  // targeted fix
  stream?(prompt: string, options: LLMOptions): AsyncIterable<string>;
}

// Implementations: providers/anthropic.ts, providers/openai.ts, providers/ollama.ts
// User picks at runtime via model selector dropdown.

// --- Toolchain Detector ---
// Auto-detects how to build, test, lint, and typecheck a repo.
// Supports multi-language repos by returning one Toolchain per detected language.
interface ToolchainDetector {
  detect(workspacePath: string): Promise<Toolchain>;
}

interface Toolchain {
  primary:      LanguageToolchain;          // the main language (based on issue context)
  secondary:    LanguageToolchain[];        // other detected languages (for awareness)
}

interface LanguageToolchain {
  language:     string;            // "typescript", "python", "go", "rust", etc.
  buildCmd:     string | null;     // "npm run build", "cargo build", null if n/a
  testCmd:      string | null;     // "npm test", "pytest", "go test ./..."
  testJsonCmd:  string | null;     // "jest --json", "pytest --tb=short -q", "go test -json"
  lintCmd:      string | null;     // "eslint .", "ruff check .", "cargo clippy"
  typecheckCmd: string | null;     // "tsc --noEmit", "mypy .", null if dynamic lang
  packageMgr:   string;            // "npm", "pip", "cargo", "go"
  installCmd:   string;            // "npm install", "pip install -r requirements.txt"
}

// Detection priority:
// 1. Check package.json scripts (test, build, lint, typecheck)
// 2. Check Makefile targets (test, lint, build)
// 3. Check CI config (.github/workflows/*.yml) for test commands
// 4. Fall back to convention-based detection (pytest.ini → pytest, jest.config → jest)
// 5. If ambiguous, prefer whatever CI uses — that's the source of truth.

// --- Test Output Parser ---
// Normalizes test output from any runner into a structured format.
// This is a CRITICAL component — regression detection depends on it.
interface TestOutputParser {
  parse(rawOutput: string, runner: string): ParsedTestResults;
}

interface ParsedTestResults {
  total:    number;
  passed:   number;
  failed:   number;
  skipped:  number;
  tests:    TestCase[];        // individual test results
  parseOk:  boolean;           // false if we couldn't parse the output
}

interface TestCase {
  name:     string;            // fully qualified: "src/auth.test.ts > login > rejects bad password"
  status:   'passed' | 'failed' | 'skipped';
  duration: number | null;     // ms
  error:    string | null;     // failure message + stack trace
}

// Implementations needed per runner:
// - jest (--json flag → structured JSON, easy)
// - pytest (--tb=short -q → text parsing, or --junitxml → XML parsing)
// - go test (-json flag → JSONL, one object per event)
// - cargo test (text output, regex-based parsing)
// - mocha, vitest, junit, rspec, etc.
//
// Fallback: if we can't parse individual test names, fall back to
// "did the exit code change?" (0=pass, nonzero=fail). Coarser but still useful.
// The fallback means we can't do per-test regression detection, only
// "tests were passing, now they're not."

// --- Verification Gate ---
// Runs all 4 checks and compares against baseline. Pure logic, no LLM.
interface VerificationGate {
  runAll(workspace: string, toolchain: Toolchain): Promise<VerificationResult>;
  compareToBaseline(current: VerificationResult, baseline: Baseline): RegressionReport;
}

interface VerificationResult {
  build:     { ok: boolean; output: string };
  typecheck: { ok: boolean; errors: string[] };
  lint:      { ok: boolean; errors: string[] };
  tests:     { total: number; passing: number; failing: string[]; output: string };
}

interface RegressionReport {
  hasRegressions: boolean;
  regressions:    string[];   // test names that were passing, now failing
  newFailures:    string[];   // tests that didn't exist in baseline
  summary:        string;     // human-readable for PR body
}

// --- Database ---
// Drizzle ORM makes this a config change, not a code change.
// SQLite (dev) -> PostgreSQL (prod): change 1 line in db/index.ts
//   import { drizzle } from 'drizzle-orm/better-sqlite3'   // dev
//   import { drizzle } from 'drizzle-orm/node-postgres'     // prod
// Same schema.ts works for both.

// --- Task Runner ---
// In-process for dev, BullMQ for prod. Same interface.
interface TaskRunner {
  enqueue(job: PipelineJob): Promise<string>;  // returns job ID
  cancel(jobId: string): Promise<void>;
  onProgress(jobId: string, cb: (event: RunEvent) => void): void;
}

// --- Sandbox ---
// Child process for dev (fast, no Docker needed), Docker for prod.
interface Sandbox {
  exec(workspacePath: string, command: string, timeout: number): Promise<ExecResult>;
  cleanup(workspacePath: string): Promise<void>;
}
```

### Adding a new LLM provider (example)

```typescript
// backend/src/providers/ollama.ts
import type { LLMProvider, PlanContext, ValidatedPlan, CodeContext,
              VerificationError, FixContext, EditBlock } from '../types';

async function call(model: string, prompt: string): Promise<string> {
  const res = await fetch('http://localhost:11434/api/generate', {
    method: 'POST',
    body: JSON.stringify({ model, prompt, stream: false }),
  });
  const data = await res.json();
  return data.response;
}

export const ollamaProvider: LLMProvider = {
  async generatePlan(context) {
    return call(context.options.model, buildPlanPrompt(context));
  },
  async generateCode(plan, context) {
    const raw = await call(context.options.model, buildCodePrompt(plan, context));
    return parseEditBlocks(raw);  // uses the robust parser with fallbacks
  },
  async fixCode(errors, context) {
    const raw = await call(context.options.model, buildFixPrompt(errors, context));
    return parseEditBlocks(raw);
  },
};
```

That's it. Register it in the provider map (`providers/index.ts`) and it shows up in the UI. The `buildPlanPrompt`, `buildCodePrompt`, and `buildFixPrompt` helpers are shared across providers — only the API call differs.

---

## 8. LLM Configuration

Users can configure per-run:

| Setting                | Default              | Options                                     |
|------------------------|----------------------|---------------------------------------------|
| Model                  | claude-sonnet-4-6    | claude-opus-4-6, gpt-4o, gemini-2.5-pro, ollama/local, etc. |
| Max attempts           | 3                    | 1-5                                         |
| Temperature            | 0.2                  | 0.0-1.0                                     |
| Max tokens             | 8192                 | 1024-32768                                  |
| Context strategy       | auto                 | full-repo, relevant-files, rag              |
| Skip plan step         | false                | true (faster, for simple issues)            |
| Allow model escalation | false                | true (uses stronger model on attempt 4)     |
| Escalation model       | claude-opus-4-6      | any configured model                        |
| Flaky test detection   | true                 | false (skips double-run, faster baseline)   |

**Bring Your Own Key (BYOK)**: Users supply their own API keys. The system stores them encrypted and passes them to the selected provider at runtime. For fully free local dev, point at **Ollama** (runs models locally, no API key needed).

**Cost tracking**: every LLM call records `tokens_in`, `tokens_out`, and estimated cost. The live dashboard shows a running total. The final PR body includes total cost for the run.

The provider interface means you're never locked in. Switching from Claude to GPT is changing one dropdown, not rewriting code.

---

## 9. Security & Resilience

| Threat                         | Mitigation                                                    |
|--------------------------------|---------------------------------------------------------------|
| LLM generates malicious code   | Run all code in ephemeral Docker containers with no network (except for package install step), read-only bind mounts where possible |
| GitHub token theft              | Encrypt at rest (AES-256), never log, never send to LLM      |
| Prompt injection via issue body | Sanitize issue text, use system prompts that constrain behavior|
| Runaway processes               | Hard timeout per container (10 min), memory/CPU limits        |
| Abuse / rate limiting           | Per-user rate limits, queue depth limits                      |
| Repo access scope               | Request minimal OAuth scopes (`repo` for private, `public_repo` for public) |
| Disk exhaustion                 | 2GB workspace limit, max 10 workspaces, immediate cleanup on failure |
| Path traversal in LLM output   | Validate all file paths from LLM are within the workspace directory |

### External API rate limit strategy

All external API calls use retry-with-exponential-backoff:

| API            | Limit                    | Strategy                                        |
|----------------|--------------------------|-------------------------------------------------|
| GitHub API     | 5000 req/hr (authed)     | Cache repo metadata aggressively (file tree, issue data). Batch requests where possible. If rate limited, pause run and resume after reset window. |
| LLM APIs       | Varies by provider       | Retry with backoff (1s, 2s, 4s, max 30s). If a provider is down, don't fail the run — let the user know and offer to retry later. |
| Ollama (local) | No limit, but slow       | No special handling, but set generous timeouts (120s per call for large models). |

### Cancellation & cleanup

Cancellation can happen at any point. Each stage registers a cleanup handler:

| Stage                  | Cancel behavior                                          |
|------------------------|----------------------------------------------------------|
| Cloning / installing   | Kill child process, delete workspace                     |
| Baseline capture       | Kill test process, delete workspace                      |
| LLM call in progress   | Abort HTTP request (AbortController), workspace preserved for retry |
| Tests running          | Kill test process, workspace preserved for retry          |
| Push in progress       | Let push complete (< 30s), then delete remote branch if PR wasn't created |
| PR creation            | Let it complete (idempotent — worst case: PR exists)     |

Every stage checks a `cancelled` flag before proceeding to the next stage. The orchestrator holds an `AbortController` per run.

---

## 10. Frontend Pages

### 10.1 Home / Issue Input
- URL input field with validation
- "Paste and go" UX — fetches issue preview immediately
- Shows: issue title, body preview, repo info, language

### 10.2 Run Configuration
- Model selector dropdown
- Max attempts slider
- Advanced settings (temperature, context strategy)
- "Generate PR" button

### 10.3 Live Run Dashboard
- Real-time stage progress: Clone → Baseline → Analyze → Plan → Generate → Verify → Push
- Verification gate status: Build ✓/✗ | Types ✓/✗ | Lint ✓/✗ | Tests ✓/✗ (N/N passing)
- Scrolling log output (like a terminal)
- Current attempt number + strategy (e.g., "Attempt 2/5 — targeted fix, addressing 2 test regressions")
- Attempt history: see what each attempt tried and why it failed
- Cancel button
- When complete: PR link, diff viewer, full verification report

### 10.4 History
- Table of past runs with status, issue link, PR link, model used
- Click to see full logs and diff

### 10.5 Settings
- GitHub connection (OAuth)
- Default model preference
- API keys for non-Claude models (stored encrypted)

---

## 11. API Endpoints

```
POST   /api/auth/github/callback    -- OAuth callback
GET    /api/auth/me                  -- current user info

POST   /api/issues/parse             -- { url } -> issue metadata + feasibility + cost estimate
POST   /api/runs                     -- { issue_url, model, config } -> run_id
GET    /api/runs                     -- list user's runs
GET    /api/runs/{id}                -- run status + metadata + attempts
GET    /api/runs/{id}/logs           -- SSE stream (supports ?since=<timestamp> for reconnection)
GET    /api/runs/{id}/logs/history   -- all past logs for a run (for replay after reconnect)
POST   /api/runs/{id}/cancel         -- cancel a run (with cleanup)
GET    /api/runs/{id}/diff           -- generated diff for best/passing attempt

GET    /api/settings                 -- user settings
PUT    /api/settings                 -- update settings
```

**SSE reconnection**: the frontend auto-reconnects on disconnect and passes `?since=<last_event_timestamp>`. The server replays missed `RunLog` entries from the database, then switches to live streaming. This means a user can close their browser, reopen it 5 minutes later, and see the full run history catch up in real-time.

---

## 12. Directory Structure

```
github-issue-to-pr/
├── pnpm-workspace.yaml
├── shared/                    # Shared types + validation (used by both frontend & backend)
│   ├── src/
│   │   ├── schemas.ts         # Zod schemas for API request/response
│   │   └── types.ts           # Inferred TypeScript types from schemas
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/                  # Next.js app
│   ├── app/
│   │   ├── page.tsx           # Home / issue input
│   │   ├── run/[id]/page.tsx  # Live run dashboard
│   │   ├── history/page.tsx   # Past runs
│   │   └── settings/page.tsx  # User settings
│   ├── components/
│   │   ├── IssuePreview.tsx
│   │   ├── RunProgress.tsx
│   │   ├── VerificationGate.tsx   # Build/Type/Lint/Test status badges
│   │   ├── AttemptTimeline.tsx    # Shows each attempt + strategy + outcome
│   │   ├── LogStream.tsx
│   │   ├── DiffViewer.tsx
│   │   └── ModelSelector.tsx
│   └── lib/
│       ├── api.ts             # API client
│       └── sse.ts             # SSE helper
│
├── backend/                   # Hono + TypeScript app
│   ├── src/
│   │   ├── index.ts           # App entrypoint
│   │   ├── types.ts           # Shared interfaces (LLMProvider, TaskRunner, Sandbox)
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   ├── issues.ts
│   │   │   ├── runs.ts
│   │   │   └── settings.ts
│   │   ├── pipeline/
│   │   │   ├── orchestrator.ts        # Coordinates all stages + retry loop + cancellation
│   │   │   ├── clone.ts               # Stage 1: clone + install deps (with failure handling)
│   │   │   ├── baseline.ts            # Stage 2: capture baseline + flaky detection + caching
│   │   │   ├── analyze.ts             # Stage 3: deep codebase analysis + context budgeting
│   │   │   ├── plan.ts                # Stage 4: LLM plan generation + validation (skippable)
│   │   │   ├── generate.ts            # Stage 5: LLM code generation + output parsing
│   │   │   ├── edit-applicator.ts     # Apply edits with fuzzy matching + fallbacks
│   │   │   ├── verify.ts              # Stage 6: verification gate (sequential, short-circuit)
│   │   │   ├── diff-sanity.ts         # Stage 8: scope/size/secrets/debug checks
│   │   │   ├── pr-creator.ts          # Stage 9: push + open PR
│   │   │   └── retry-strategy.ts      # Smart retry logic (targeted/fresh/escalation)
│   │   ├── toolchain/                 # Language detection + test output parsing
│   │   │   ├── detector.ts            # Auto-detect build/test/lint/typecheck commands
│   │   │   ├── parsers/               # Test output parsers (one per runner)
│   │   │   │   ├── jest.ts
│   │   │   │   ├── pytest.ts
│   │   │   │   ├── go-test.ts
│   │   │   │   ├── cargo-test.ts
│   │   │   │   └── fallback.ts        # Exit-code-only fallback for unknown runners
│   │   │   └── index.ts               # Pick parser based on detected toolchain
│   │   ├── providers/             # LLM provider implementations (pluggable)
│   │   │   ├── anthropic.ts       # Claude
│   │   │   ├── openai.ts          # GPT
│   │   │   ├── ollama.ts          # Local models (free)
│   │   │   └── index.ts           # Provider registry
│   │   ├── db/
│   │   │   ├── index.ts           # Drizzle client (SQLite default, Postgres-ready)
│   │   │   ├── schema.ts          # Drizzle schema (users, runs, run_logs)
│   │   │   └── migrations/
│   │   ├── services/
│   │   │   ├── github.ts          # Octokit wrapper
│   │   │   └── sandbox/
│   │   │       ├── child-process.ts   # Dev: runs commands via child_process
│   │   │       └── docker.ts          # Prod: runs commands in Docker containers
│   │   ├── queue/
│   │   │   ├── in-process.ts      # Dev: simple EventEmitter-based runner
│   │   │   ├── bullmq.ts          # Prod: BullMQ + Redis (opt-in)
│   │   │   └── index.ts           # Picks implementation based on config
│   │   └── config.ts
│   ├── package.json
│   └── tsconfig.json
│
├── docker/
│   ├── Dockerfile.backend
│   ├── Dockerfile.worker
│   ├── Dockerfile.sandbox     # Base image for code execution
│   └── docker-compose.yml
│
├── .env.example
└── README.md
```

---

## 13. Build Plan (Phased)

### Phase 1 — Walking skeleton with baseline (Week 1-2)
- [ ] Monorepo setup (pnpm workspaces): `frontend/`, `backend/`, `shared/`
- [ ] `shared/` package: Zod schemas + inferred types for API contracts
- [ ] Hono server with `/api/issues/parse` endpoint + feasibility check
- [ ] Drizzle ORM + SQLite setup + migrations (users, runs, baselines, attempts, run_logs)
- [ ] GitHub OAuth flow (direct, no auth library)
- [ ] Basic Next.js frontend with issue URL input + preview + cost estimate display
- [ ] Clone pipeline: `--depth=20`, detect toolchain, install deps (with failure handling)
- [ ] Toolchain detector: support JS/TS (package.json) + Python (pytest/setup.py) to start
- [ ] **Baseline capture**: run build + typecheck + lint + tests, store results
- [ ] First LLM provider: Anthropic (or Ollama for fully free local dev)
- [ ] Plan-then-code: two separate LLM calls (plan → validate → code)
- [ ] Edit applicator: exact match + whitespace-normalized match (fuzzy in Phase 2)
- [ ] LLM output parser: search/replace block format + unified diff fallback
- [ ] Apply edits, push branch, open PR
- [ ] In-process task runner (EventEmitter) + SSE log streaming with `?since=` replay
- [ ] Workspace size limit (2GB) + immediate cleanup on completion
- **Goal**: `pnpm dev` → paste URL → get a PR with baseline captured. Zero paid services.

### Phase 2 — Verification gate + retry loop (Week 3-4)
- [ ] Sequential verification gate with short-circuit: build → typecheck → lint → test
- [ ] Test output parsers: jest (JSON) + pytest (text) + fallback (exit-code-only)
- [ ] Regression detection: compare against baseline, exclude flaky tests
- [ ] Flaky test detection: double-run during baseline capture (configurable)
- [ ] Baseline caching: keyed on (repo, branch, commit SHA)
- [ ] Smart retry loop: targeted fix → fresh approach → model escalation (opt-in)
- [ ] Best-attempt selection for graceful failure (draft PR with diagnostics)
- [ ] Workspace rollback between attempts (clean slate each time)
- [ ] Fuzzy edit matching: Levenshtein similarity + line-number fallback
- [ ] Diff sanity checker: scope, size, secrets, debug artifacts, path traversal
- [ ] Second LLM provider: OpenAI (to prove the interface works + enable escalation)
- [ ] Ollama provider for fully offline/free usage
- [ ] Attempt tracking in DB + attempt timeline in frontend
- [ ] Cost tracking: tokens + estimated USD per attempt, running total in dashboard
- [ ] Cancellation with per-stage cleanup handlers
- **Goal**: PRs that provably pass tests. Verification report on every PR. Cost visible.

### Phase 3 — Polish + multi-model (Week 5-6)
- [ ] Model selector dropdown in frontend
- [ ] Run history page
- [ ] Diff viewer in frontend
- [ ] Settings page (default model, API keys stored encrypted, escalation config)
- [ ] Duplicate run detection (same repo + issue)
- [ ] Context window budget management (rank files, truncate, warn for small models)
- [ ] Test output parsers: go test (JSON) + cargo test (text)
- [ ] Rate limiting (per-user) and error handling
- [ ] External API retry-with-backoff (GitHub, LLM providers)
- [ ] Low-confidence mode UX (clear warnings when no tests detected)
- **Goal**: production-quality UX, multi-language support

### Phase 4 — Scale + harden (Week 7-8)
- [ ] Docker sandbox implementation (swap via env var)
- [ ] BullMQ + Redis task runner implementation (swap via env var)
- [ ] PostgreSQL Drizzle config (swap via env var)
- [ ] Workspace pool with max capacity + eviction policy
- [ ] Prompt injection defenses
- [ ] Multi-language toolchain support (Makefile, CI-based detection)
- [ ] Deploy to Fly.io / Railway (free tier)
- **Goal**: production-ready, all pluggable pieces proven

---

## 14. Key Design Decisions

**Why interfaces over libraries?**
Libraries lock you in. An `LLMProvider` interface with a 20-line Ollama implementation is easier to maintain (and swap) than learning a SDK's abstraction layer. We use libraries (Octokit, Drizzle) only where they earn their weight.

**Why SQLite by default?**
Zero setup. No database server to run. `npm install && npm run dev` just works. Drizzle ORM means the same schema works on PostgreSQL when you outgrow SQLite — change one import.

**Why in-process queue by default?**
Redis is another process to manage. For local dev and single-user use, an EventEmitter-based task runner is sufficient. When you need horizontal scaling, swap in BullMQ + Redis via config. Same `TaskRunner` interface.

**Why child_process before Docker?**
Docker is great for production isolation but annoying for local dev (Docker Desktop, build times, volume mounts). Start with `child_process.exec()` for running tests locally. Toggle to Docker via an env var when deploying.

**Why no Vercel AI SDK / LangChain?**
They add abstraction weight and opinions. Our `LLMProvider` interface is ~5 lines. Implementing it for a new provider is one file with a `fetch` call. No dependency to learn, no breaking changes to track, no bundle bloat.

**Why Hono?**
~14KB, built-in SSE, first-class TypeScript, runs on Node/Bun. Free, lightweight, and the router can be swapped for Fastify/Express without touching route handlers (Hono's API is standard `Request/Response`).

**Why Drizzle?**
Lighter than Prisma (no generated client), SQL-like control, full type safety, and supports both SQLite and PostgreSQL from the same schema file. The key enabler for the SQLite-to-Postgres upgrade path.

**Why SSE with replay instead of WebSocket?**
One-way server-to-client streaming for logs. SSE auto-reconnects natively. Combined with `?since=` replay from the database, users never lose log history even if they close the browser mid-run. No library needed — just `ReadableStream`.

**Why `--depth=20` instead of `--depth=1`?**
`--depth=1` is faster but breaks two things: (1) pattern analysis needs recent commit history to understand how this repo makes changes, and (2) pushing to a fork from a depth-1 clone is unreliable. 20 commits is the sweet spot — fast clone but enough history to be useful.

**Why plan-then-code instead of one-shot?**
Forcing the LLM to plan before coding reduces hallucination and scoping errors. It's a prompt engineering technique, not a safety gate — but it measurably improves code quality. Made optional for simple issues where the overhead isn't worth it.

**Why sequential verification gate with short-circuit?**
If build fails, running tests is pointless — it wastes 5-30 minutes and produces noise. Short-circuiting gives the retry loop a focused error ("build failed at line X") instead of a cascade of secondary failures. Earlier error = better fix.

**Why fuzzy edit matching?**
LLMs get whitespace and surrounding context wrong ~30-40% of the time. Exact-match-only would reject edits that are semantically correct but have minor formatting differences. The fuzzy fallback chain (exact → whitespace-normalized → Levenshtein → line-number) recovers most of these.

**Why double-run for flaky test detection?**
A single flaky test can burn all retry attempts as the system tries to "fix" a test that randomly fails. Running baseline tests twice and excluding flippers eliminates this class of false positives. It costs extra time upfront but saves retry cycles. Made configurable for users who want speed.

**Why baseline caching?**
Running a full test suite can take 5-60 minutes. If a user runs Issue-to-PR twice on the same repo (same branch, same commit), there's no reason to re-run the baseline. The cache key is `(repo_url, branch, commit_sha)` — any code change invalidates it automatically.

**Why track cost per attempt?**
Users need to know what they're paying for. A run that took 5 attempts and burned $2.40 in API calls should show that clearly. Cost transparency builds trust and helps users pick the right model/attempt tradeoff.

---

## 15. Open Questions

### Resolved
- ~~**Cost tracking**~~ → Yes. Track tokens + estimated cost per attempt, show in dashboard and PR body.
- ~~**Human-in-the-loop**~~ → Not for v1. The verification gate is the quality gate. User reviews the PR after it's opened. A pre-push approval step adds UX friction for marginal safety benefit since the PR itself is a review checkpoint.

### Still Open
1. **Fork vs. direct push** — Should we always fork, or push directly when the user has write access? Forking is safer but adds complexity (syncing, permissions). Leaning toward: push directly if write access, fork if not.
2. **Monorepo support** — How do we handle monorepos where the issue only affects one package? The toolchain detector needs a way to scope test/build commands to a subdirectory. Possible: detect workspace structure (pnpm/yarn workspaces, Cargo workspace) and run tests only for the affected package.
3. **Private repos** — Need `repo` OAuth scope. Should we support fine-grained PATs as an alternative? PATs are simpler for self-hosted deployments.
4. **Test suite timeout tuning** — 15-minute baseline timeout is arbitrary. Some repos have 2-hour test suites. Should we let users configure a custom test command that runs a subset? (e.g., "only run unit tests, skip integration")
5. **LLM-generated tests** — Should we ask the LLM to write a test for the fix? This proves the fix works but adds complexity (the test itself could be wrong). Could be a Phase 3+ feature.
6. **Workspace persistence for debugging** — After a failed run, should we keep the workspace around so the user can inspect it? Or always clean up? Tradeoff: disk space vs. debuggability.
7. **Multi-issue runs** — Can a user submit multiple related issues to be fixed in one PR? The pipeline assumes one issue = one PR today.
