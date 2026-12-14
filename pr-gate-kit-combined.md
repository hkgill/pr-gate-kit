# PR Gate Kit (combined)

Source: `pr-gate-kit.zip` — all files concatenated below.

---

## File: README.md

# PR Gate Kit (Anti-AI-Slop PR Process)

Drop these files into the root of your repository to enforce an evidence-backed `/pr-gate` Cursor slash command and PR review process for external contributors.

## Included Files

- `.cursor/commands/pr-gate.md` — The `/pr-gate` Cursor slash command (read-only audit, hard diff caps, commit SHA binding, system reuse & blast-radius check, AI-slop/test-theater scan, real command verification, and `[HUMAN REQUIRED]` sections).
- `.github/pull_request_template.md` — PR template directing contributors to paste the `/pr-gate` report.
- `.github/CODEOWNERS` — Protects `.cursor/commands/`, `.github/`, and `package.json` from unapproved edits.
- `EXTERNAL_PR_PROCESS.md` — Companion rollout playbook, 5-line pre-coding design check, 30-second reviewer bounce-back macro, anti-gaming CI checklist, and team announcement message.

## Quick Setup (5 minutes)

1. Copy `.cursor/` and `.github/` into your repository root.
2. Open `.cursor/commands/pr-gate.md` and customize the **Configuration** section at the top (`BASE_BRANCH`, line/file limits, and exact lint/typecheck/test/build commands).
3. Update `@your-org/internal-maintainers` in `.github/CODEOWNERS`.
4. Share the rollout message from `EXTERNAL_PR_PROCESS.md` with your external team.


---

## File: EXTERNAL_PR_PROCESS.md

# External Team PR Process & Anti-Slop Enforcement Playbook

A Cursor slash command alone is only half the battle — if an external team is under delivery pressure, they will skip it, ignore `BLOCKED` verdicts, or paste stale output and keep pushing changes. This playbook pairs [`pr-gate-command.md`](./.cursor/commands/pr-gate.md) with lightweight human and CI guardrails so your internal engineers stop burning hours untangling half-baked AI PRs.

---

## 1. Repository Setup (15 Minutes)

1. **Add the Cursor slash command:**
   Copy [`pr-gate-command.md`](./.cursor/commands/pr-gate.md) into your repository at:
   ```text
   .cursor/commands/pr-gate.md
   ```
   Customize the 6 config values at the top (`BASE_BRANCH`, line limits, and exact `lint` / `typecheck` / `test` / `build` commands).

2. **Add a matching GitHub PR template:**
   Create `.github/pull_request_template.md` with a short pointer so every new PR opens with the exact expectation:
   ```markdown
   <!--
   STOP: Before opening this PR for review, run `/pr-gate` in Cursor
   and paste the complete output below, then fill all [HUMAN REQUIRED] sections.
   PRs without a passing `/pr-gate` report matching the latest commit SHA
   will be returned unreviewed.
   -->

   [Paste full `/pr-gate` output here]
   ```

3. **Lock down the guardrails with `CODEOWNERS`:**
   Ensure the external team **cannot silently edit or weaken** the rules, CI checks, or core infrastructure without internal maintainer approval:
   ```text
   # .github/CODEOWNERS
   /.cursor/commands/           @your-org/internal-maintainers
   /.github/                    @your-org/internal-maintainers
   /prisma/migrations/          @your-org/internal-maintainers
   package.json                 @your-org/internal-maintainers
   ```

---

## 2. Why Each Mechanism Stops "AI Slop"

| Failure Mode | How `/pr-gate` + Process Stops It |
| :--- | :--- |
| **Blind "Accept All" in Cursor without understanding** | `[HUMAN REQUIRED]` sections force the author to write the root cause, rejected alternative, and **single riskiest line** in plain English. Plus a **30–60s voiceover video** makes it impossible to hide zero comprehension. |
| **Pasting fake or stale audit results** | **Commit SHA binding** (`Audited Commit: <sha>`). If they push commits after running `/pr-gate`, the SHA mismatches the PR HEAD and the PR is bounced back immediately. |
| **Cursor rubber-stamping its own code** | The command is strictly **read-only** (forbids editing code during audit), requires **exact shell command output + exit codes**, and requires **`file:line` citations** for every claim. |
| **1,500-line "kitchen sink" mega-PRs** | Hard cap of **350 prod lines** and **12 non-test files**. Forces logical splitting into small, reviewable PRs. |
| **Reinventing existing helpers (no system context)** | Step 2 forces Cursor to search the repo for existing utilities/patterns and list what was reused vs. newly created — exposing duplicate code before review. |
| **"Test Theater" & weakening existing tests** | Step 4 explicitly flags any modified/skipped/deleted *existing* tests and hunts for over-mocked or assertion-less AI tests. |
| **"Works on my machine" broken UI / hidden 500s** | Mandatory **≤ 2 min unedited screen recording** with **DevTools Console & Network tabs open**, showing **Before/Repro -> After + 1 error/edge case**. |

---

## 3. High-Leverage Additions Beyond the Slash Command

### A. The "5-Line Design Check" Before Coding (Biggest Time-Saver)
The biggest cost of offshore AI slop isn't reviewing it — it's discovering after 3 days that they built the wrong abstraction in the wrong layer.

Require a **5-line comment on the ticket** *before* writing code for any task expected to exceed ~150 lines or touch shared code:
1. **Files I plan to touch** (3–6 paths)
2. **Existing pattern I'm copying** (1 `file:line` reference in the repo)
3. **Data / API / Schema changes** (if any)
4. **Edge cases I will test** (2–3 bullets)
5. **Open questions** (anything unclear about system behavior)

An internal engineer gives a 2-minute thumbs-up or course-corrects *before* Cursor generates 800 lines in the wrong direction.

### B. The "30-Second Bounce-Back" Rule for Internal Reviewers
Internal engineers should **never start reading code** on a PR that fails triage. Check these 5 things in 30 seconds:
1. Verdict is `READY FOR HUMAN REVIEW` (not `BLOCKED`)
2. `Audited Commit` SHA matches the PR's latest commit
3. Under the line/file cap (or explicitly pre-approved)
4. Zero leftover `[HUMAN REQUIRED]` tags, and answers aren't copy-pasted fluff
5. Video/proof attached and CI is green

If **any** check fails, convert the PR to **Draft** (or Request Changes) and paste this exact macro:

> **PR Triage — Returned Before Code Review**
> This PR is missing required pre-review gate items:
> - [ ] Run `/pr-gate` on the latest commit (`<sha>`) and paste the updated output
> - [ ] Resolve `BLOCKED` items / reduce diff under the 350 prod-line cap
> - [ ] Complete all `[HUMAN REQUIRED]` sections (root cause, riskiest area, rollback)
> - [ ] Attach a ≤ 2 min video recording with DevTools Console + Network open showing happy path + 1 edge/error case
>
> Please update and re-request review once all items are green.

### C. Lightweight GitHub Actions to Prevent Gaming
Add a small `.github/workflows/pr-gate-check.yml` so GitHub enforces the mechanical rules automatically (zero human effort):
- **Reject leftover placeholders:** Fail the check if the PR description still contains `[HUMAN REQUIRED]` or `BLOCKED — DO NOT OPEN PR`.
- **Enforce PR size cap:** Fail (or require a `size-exception-approved` label from a maintainer) when non-test/non-lockfile changes exceed 350 lines.
- **Verify SHA freshness:** Extract `Audited Commit: \`<sha>\`` from the PR body and warn/fail if it doesn't match `github.event.pull_request.head.sha` (prefix match).
- **Run real CI independently:** Lint, typecheck, test, and build always run in GitHub Actions — `/pr-gate` saves CI cycles and surfaces issues early, while CI remains the source of truth.

---

## 4. Rollout Message You Can Send to the External Team

> **New PR Submission Process (Effective Immediately)**
>
> To speed up our review turnaround and cut down back-and-forth on PRs, we've added a mandatory pre-PR audit command in the repo at `.cursor/commands/pr-gate.md`.
>
> **For every PR going forward:**
> 1. **Small PRs only:** Keep PRs under **350 production lines** and **12 non-test files** (split larger features into stacked/incremental PRs). For non-trivial tasks, post a 5-line plan on the ticket before coding.
> 2. **Run `/pr-gate` in Cursor** after your final commit (with a clean working tree). If it outputs `BLOCKED`, fix the blockers and re-run it.
> 3. **Paste the full `/pr-gate` report** into your GitHub PR description and fill out every `[HUMAN REQUIRED]` section in your own words.
> 4. **Attach a ≤ 2 min Loom/video** (for UI/flow changes) with DevTools Console + Network visible, showing before/after + one error/edge case and a brief voiceover of what changed.
>
> **Important:** Our reviewers will triage PRs against this checklist first. PRs missing the `/pr-gate` report, with a stale commit SHA, over the line cap, or missing video proof will be returned unreviewed until complete.


---

## File: .github/pull_request_template.md

<!--
STOP: Before opening this PR for review, run `/pr-gate` in Cursor
and paste the complete output below, then fill all [HUMAN REQUIRED] sections.
PRs without a passing `/pr-gate` report matching the latest commit SHA
will be returned unreviewed.
-->

[Paste full `/pr-gate` output here]


---

## File: .github/CODEOWNERS

```
# Protect PR gate rules, CI guardrails, and sensitive repo configs
# Replace @your-org/internal-maintainers with your actual GitHub team handle
/.cursor/commands/           @your-org/internal-maintainers
/.github/                    @your-org/internal-maintainers
package.json                 @your-org/internal-maintainers
```


---

## File: .cursor/commands/pr-gate.md

# `/pr-gate` — Mandatory Pre-PR Quality & Anti-Slop Audit

> **Placement in repo:** Save this file at `.cursor/commands/pr-gate.md`
> **Usage:** Before opening or requesting review on any PR, run `/pr-gate` in Cursor Agent chat and paste the generated Markdown report into your GitHub PR description, then complete all `[HUMAN REQUIRED]` sections.

---

## Configuration (Maintainers: customize for your repo)

- **Base branch:** `origin/main` *(change to `origin/develop` if needed)*
- **Max production lines changed (additions + deletions, excluding tests/lockfiles/generated):** `350`
- **Max total lines changed (including tests, excluding lockfiles/generated):** `700`
- **Max non-test files modified:** `12`
- **Required verification commands** *(replace `AUTO-DETECT` with your exact repo commands)*:
  - Lint: `AUTO-DETECT` *(e.g. `npm run lint`)*
  - Typecheck: `AUTO-DETECT` *(e.g. `npm run typecheck`)*
  - Tests: `AUTO-DETECT` *(e.g. `npm test`)*
  - Build: `AUTO-DETECT` *(e.g. `npm run build`)*

---

## Instructions for Cursor (STRICT — FOLLOW EXACTLY)

You are acting as a **strict, skeptical Staff Engineer** auditing a Pull Request before it is allowed to reach human reviewers. Your job is to **catch half-baked changes, missing system context, AI-generated bloat, weak tests, and unverified assumptions**.

### Non-Negotiable Rules
1. **Read-Only Audit:** Do **NOT** edit source files, fix failing tests, or modify code during this command. Only run read-only inspection commands (`git`, search/grep) and verification commands (lint, typecheck, test, build). If you find problems, report them and mark the PR `BLOCKED`.
2. **Zero Fabrication:** Never guess, assume, or summarize from memory. Every line count, file path, symbol reference, and test result MUST come from commands you actually execute in this turn.
3. **Cite Exact Evidence:** Every code finding and reuse reference MUST include an exact `path/to/file.ext:line` citation.
4. **Never Auto-Fill Human Sections:** Leave every `[HUMAN REQUIRED]` placeholder untouched in the final PR report so the author is forced to write it in their own words and reviewers can immediately spot skipped sections.
5. **No Soft-Pedaling:** If any hard gate fails, you MUST set the verdict to `BLOCKED — DO NOT OPEN PR` and list the exact blockers at the top.

---

### Step 1: Collect Git State & Enforce Hard Size Limits

Run shell commands to inspect the exact branch state against the base branch:
- Current branch, `HEAD` short SHA (`git rev-parse --short HEAD`), and merge-base SHA (`git merge-base <BASE_BRANCH> HEAD`).
- Working tree cleanliness (`git status --short`). **Uncommitted or untracked changes = BLOCKER.**
- Full file list and line counts (`git diff --numstat <BASE_BRANCH>...HEAD`).
- Categorize every changed file into:
  1. **Production code**
  2. **Test code**
  3. **Config / CI / Dependencies / Migrations / Lockfiles / Generated files**
- Compute exact totals (additions + deletions) for Production vs. Test vs. Total (excluding lockfiles & generated files).
- **Hard Gate Checks:**
  - Production lines changed > `MAX_PROD_LINES` -> **BLOCKER** (unless PR is explicitly split or pre-approved by a maintainer).
  - Non-test files changed > `MAX_FILES_CHANGED` -> **BLOCKER**.
  - Uncommitted local changes present -> **BLOCKER**.
  - Unrelated "drive-by" formatting changes, out-of-scope file edits, or changes to `.cursor/commands/` or `.github/` -> **BLOCKER**.
  - Any new third-party dependency, database migration, environment variable, or config change -> **FLAG PROMINENTLY** (requires explicit justification).

---

### Step 2: System Context, Reuse & Blast Radius Audit

Because external contributors may not know the full codebase, inspect the surrounding system before judging the diff:
1. **Pattern & Reuse Check:** For every new helper, utility, hook, service, API client, UI component, or validation schema introduced in the diff, search the codebase for existing equivalents or conventions in sibling directories.
   - List existing repo modules/patterns that this PR correctly reuses (with `file:line`).
   - Flag any **reinvented wheel** (duplicating an existing utility/component) or **pattern drift** (introducing a new style/library/state pattern that contradicts the rest of the repo) as a **BLOCKER** or **WARNING**.
2. **Blast Radius (Callers & Consumers):** For every modified exported function, type, API route, database schema, shared component, or config key, search the codebase for all callers/consumers and list the top impacted areas (`file:line`).
3. **Side Effects:** Note whether this PR touches authentication/authorization, billing/payments, database schemas, caching, queues/cron jobs, feature flags, or external APIs.

---

### Step 3: Deep AI-Slop & Code Quality Audit

Read the full `git diff <BASE_BRANCH>...HEAD` carefully and hunt specifically for these common AI-generated failure modes:

1. **Type & Lint Escapes (BLOCKER unless strictly justified):**
   - New `any`, `as unknown as`, `!` non-null assertions, `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `# type: ignore`, `# noqa`, or disabled compiler/linter rules.
2. **Silent Failures & Fake Fallbacks (BLOCKER):**
   - Empty `catch` blocks, `catch` blocks that only log and return `null`/`[]`/`{}`/mock data, swallowed promise rejections, or overly broad `try/catch` hiding bugs.
3. **Speculative / Dead / Bloated Code (WARNING or BLOCKER):**
   - Unused functions, imports, variables, or props.
   - Single-use wrapper functions, premature interfaces/factories, or defensive branches for impossible states.
   - Commented-out code, `TODO`/`FIXME` placeholders, leftover `console.log` / `print` / `debugger` statements, or verbose AI-style comments explaining obvious syntax.
4. **Security & Data Integrity (BLOCKER):**
   - Hardcoded secrets, tokens, URLs, user/org IDs, or test credentials.
   - Missing auth, permission, or tenant/org scoping checks on new or modified endpoints/queries.
   - Unvalidated user input, raw SQL concatenation, unsafe HTML injection, or sensitive data logged to stdout.
5. **Performance & Lifecycle Hygiene (WARNING or BLOCKER):**
   - N+1 database queries or API calls inside loops.
   - Unbounded queries/fetches without limits or pagination.
   - Missing cleanup for timers, subscriptions, event listeners, or abort controllers.

For every issue found, record: `Severity (BLOCKER/WARNING) | File:Line | Category | Concrete Issue`.

---

### Step 4: Test Quality & Anti-"Test Theater" Audit

Inspect all test files added, modified, or deleted in the diff:
1. **Existing Test Tampering Check (CRITICAL):**
   - List **every existing test file modified or deleted** in the diff.
   - Check if any assertions were weakened, removed, skipped (`.skip`, `xit`, `pytest.mark.skip`), or rewritten just to make CI pass. Any unexplained weakening or deletion of existing tests = **BLOCKER**.
2. **Coverage of New/Changed Behavior:**
   - Does every new behavior or bug fix have corresponding automated tests?
   - Are both the **happy path** AND at least one **edge/error case** tested?
   - Missing tests for non-trivial production logic = **BLOCKER**.
3. **Test Theater Detection (BLOCKER if prevalent):**
   - Flag tests that mock the unit under test or over-mock so heavily they only verify mock wiring.
   - Flag tautological/weak assertions (`expect(x).toBeDefined()`, `expect(true).toBe(true)`, snapshot-only tests with no behavioral assertions).
   - Flag tests that duplicate production implementation logic verbatim instead of testing observable outcomes.

---

### Step 5: Execute Real Verification Commands

Run the configured (or auto-detected from `package.json`, `Makefile`, `pyproject.toml`, etc.) commands for:
1. **Lint**
2. **Typecheck**
3. **Automated Tests** (run relevant test suites and note if full suite was run)
4. **Build**

For each command, capture:
- The **exact command** executed
- **Exit code** (`0` or non-zero)
- **Verbatim summary line** (e.g., `42 passed, 0 failed, 0 skipped` or exact error snippet)

Any non-zero exit code or skipped/unrun required check = **BLOCKER**.

---

### Step 6: Output the PR Report

Output **ONLY** the following Markdown template filled with verified evidence. Do not add conversational fluff before or after the report so the author can copy-paste it directly into the GitHub PR description.

```markdown
## PR Gate Verdict: [READY FOR HUMAN REVIEW | BLOCKED — DO NOT OPEN PR]

> **Audited Commit:** `<HEAD_SHORT_SHA>` | **Base:** `<BASE_BRANCH>` (`<MERGE_BASE_SHA>`) | **Working Tree:** `<Clean | DIRTY>`
> *Note to reviewer: If the PR's latest commit SHA does not match `<HEAD_SHORT_SHA>`, this audit is stale and the PR should be bounced back.*

<!-- If BLOCKED, list every blocker here with file:line. If READY, state "None." -->
### Blockers to Resolve Before Review
- [List blockers here, or "None."]

---

## 1. Problem, Root Cause & Design Context `[HUMAN REQUIRED]`
> *Author must fill this in plain English. Do not let AI auto-generate generic filler.*

- **Ticket / Issue Link:** `[HUMAN REQUIRED: paste link]`
- **What was broken or missing (and what breaks if we don't ship this)?**
  `[HUMAN REQUIRED]`
- **Root cause / Why did this happen?** *(For bugs: explain root cause, not just the symptom. For features: explain where this fits in the system.)*
  `[HUMAN REQUIRED]`
- **Why this approach — and what alternative did you consider and reject?**
  `[HUMAN REQUIRED]`
- **Single riskiest area/line in this PR for the reviewer to scrutinize closely:**
  `[HUMAN REQUIRED: cite file:line and explain the risk]`
- **Rollback plan:** *(How do we safely revert this in production if it causes an incident?)*
  `[HUMAN REQUIRED]`

---

## 2. Live Proof & Walkthrough `[HUMAN REQUIRED]`
> *Required for all UI, user-flow, and observable behavior changes. PRs without proof will be returned unreviewed.*

- **Video Recording Link (Loom / MP4, ≤ 2 min, unedited):** `[HUMAN REQUIRED: paste link or mark N/A for pure refactor/backend-only]`
  - [ ] Shows **Before / Bug Repro** (or baseline state) and **After**
  - [ ] Shows **Happy path** + at least **1 edge or error case** (invalid input, empty state, API error, etc.)
  - [ ] **Browser DevTools Console + Network tabs visible** (0 console errors, real API calls — not mocked)
  - [ ] Includes **30–60s voiceover** explaining what changed and why
- **Backend / API / CLI Proof (if no UI):**
  `[HUMAN REQUIRED if backend-only: paste real curl/request + response or terminal trace against local/staging environment]`

---

## 3. Automated Scope & Size Gate

| Metric | Actual | Limit | Status |
| :--- | :---: | :---: | :---: |
| Production lines changed (`+add / -del`) | `<X>` (`+<A>/-<D>`) | `≤ 350` | `<PASS / BLOCKER>` |
| Test lines changed (`+add / -del`) | `<Y>` (`+<A>/-<D>`) | — | `INFO` |
| Total non-generated lines changed | `<Z>` | `≤ 700` | `<PASS / BLOCKER>` |
| Non-test files touched | `<N>` | `≤ 12` | `<PASS / BLOCKER>` |
| Uncommitted / untracked files | `<0 / N>` | `0` | `<PASS / BLOCKER>` |
| Out-of-scope / drive-by edits | `<None / list>` | `None` | `<PASS / BLOCKER>` |

- **New dependencies added:** `<None | list with justification needed>`
- **DB migrations / schema changes:** `<None | list files>`
- **New/changed env vars, configs, or feature flags:** `<None | list>`

---

## 4. System Context, Reuse & Blast Radius

- **Existing repo patterns/utilities reused:**
  - `<path/to/file:line — what was reused>`
- **New abstractions/helpers introduced & duplicate check:**
  - `<path/to/file:line — confirm whether an existing helper exists in the repo; flag duplicates>`
- **Blast radius (callers & consumers of modified symbols/routes):**
  - `<path/to/caller:line — how it is affected>`
- **High-risk domains touched:** `<None | Auth / Billing / DB Schema / Caching / Queues / Public API>`

---

## 5. AI-Slop & Code Quality Audit

| Check | Status | Findings (`file:line`) |
| :--- | :---: | :--- |
| Type & lint escapes (`any`, `@ts-ignore`, `eslint-disable`, etc.) | `<PASS/WARN/BLOCKER>` | `<None or citations>` |
| Silent failures / swallowed errors / hardcoded fallbacks | `<PASS/WARN/BLOCKER>` | `<None or citations>` |
| Dead code, debug logs, TODOs, speculative bloat | `<PASS/WARN/BLOCKER>` | `<None or citations>` |
| Security, auth/tenant scoping & input validation | `<PASS/WARN/BLOCKER>` | `<None or citations>` |
| Performance, N+1 queries & resource cleanup | `<PASS/WARN/BLOCKER>` | `<None or citations>` |

---

## 6. Tests & Real Verification Evidence

### Command Execution Log
| Check | Exact Command Run | Exit Code | Verbatim Summary |
| :--- | :--- | :---: | :--- |
| Lint | `<cmd>` | `<0 / N>` | `<output summary>` |
| Typecheck | `<cmd>` | `<0 / N>` | `<output summary>` |
| Tests | `<cmd>` | `<0 / N>` | `<X passed, Y failed, Z skipped>` |
| Build | `<cmd>` | `<0 / N>` | `<output summary>` |

### Test Quality & Integrity Audit
- **Existing tests modified, skipped, or deleted:** `<None | list every file:line and why>`
- **New tests added:** `<list test files and behaviors/edge cases covered>`
- **Test theater / over-mocking flags:** `<None | list file:line with specific concern>`

---

## 7. Author Accountability Sign-Off `[HUMAN REQUIRED]`

- [ ] I personally read **every single changed line** in the GitHub diff (not just accepted AI edits).
- [ ] I ran the app and manually tested both the happy path and failure/edge cases locally.
- [ ] I did not weaken, skip, or delete existing tests to make CI pass.
- [ ] **AI Disclosure:** `[HUMAN REQUIRED: briefly note which files/parts were AI-assisted and how you verified their correctness]`
```

