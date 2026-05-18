---
name: bloat-and-rot
description: Periodic, language-agnostic health check for any codebase — line counts, dead code, duplication judgment, file-size watchlist, vestigial references. Methodology distilled from many review cycles on a real coding-agent project; the concrete examples are labeled provenance, not requirements. Triggers on "bloat and rot", "health check", "code review for bloat", "find dead code".
version: "1.1"
allowed-tools: Bash, Read, Grep, Glob
---

## Purpose

Be the last line of defense against codebase rot. Do this as a **ritual**, not once. Each pass catches the smells that accumulated since the last pass. The goal is honest structural health — not perfection, not mechanical rule-following.

This skill is language-agnostic. The smells and judgment below apply to any language; the **Ritual** section starts by detecting the codebase's shape so the commands fit the project. Concrete code names in examples come from the project this was distilled on (a Python/Go coding agent) — they are **illustrations of the pattern, not things to grep for**.

## What "public symbol" means per language

Several smells hinge on "the public/exported symbols of a module." Resolve that per language:

| Language | Public-symbol surface |
|---|---|
| Python | names in `__all__`; otherwise top-level non-`_` `def`/`class`/constants; package re-exports in `__init__.py` |
| JS/TS | `export` / `export default`; barrel re-exports in `index.ts` |
| Go | capitalized (exported) identifiers in a package |
| Rust | `pub` items; `pub use` re-exports in `mod.rs`/`lib.rs` |
| Java/Kotlin | `public` types and members |
| Ruby | non-`private` module/class methods and constants |
| Other | the language's equivalent of "visible outside its defining file" |

Wherever the steps below say "public symbol," apply the row for the project's language.

## The Four Smells

### 1. Dead code

The highest-ROI finding. Dead code compounds — it accretes around removed features, renamed concepts, and abandoned refactors.

**How to find it:**
- For every public symbol (see table above), grep for its name across source and tests
- Anything defined but referenced only in its own file, only in the export list, or only in tests is a candidate
- Pay special attention after major refactors — old concepts leave ghost references

**Common patterns** (illustrated with names from the source project — yours will differ):
- Functions that wrap newer functions but are never called (`_estimate_resume_history_tokens` wrapping `_estimate_resume_history_budget_components`)
- Constants defined and re-exported but never imported (`MAX_COMPACTION_RECENT_FAILURES` after a module was deleted)
- Old contract types that were superseded (`SessionCompactionSummary` after v5 replaced it with `replacement_messages`)
- Two parallel entry points where only the newer is wired (`build_runtime_context_prefix_messages` alongside `build_runtime_context_injection_plan`)

**Verify before flagging:** If a symbol appears in tests but not in source, it's not truly dead — tests are callers. If it's only in the export list with no importers, it's dead public API.

### 2. Duplication judgment (the critical one)

**Don't apply DRY mechanically.** Flag structural similarities, then apply a second filter before recommending extraction.

**The filter questions:**
1. Does the shared code belong at the same abstraction boundary?
2. Would extraction couple modules that currently have clean separate responsibilities?
3. Is this actually two independent implementations that happen to look alike today?

**Example where extraction WAS right** (from the source project):
- A serialization-fixture helper duplicated across 3 test files that all validated the *same* serialization contract — extracting to a shared test-helpers module reduced maintenance cost without creating bad coupling.

**Example where extraction was WRONG** (from the source project):
- A ~5-line metadata iterator appeared in a persistence module and a discovery module. Extracting would have coupled persistence to discovery at a private seam. Two independent implementations were correct — same code, different responsibilities.

**Rule of thumb:** The first copy is free, the second copy is a warning, the third copy usually earns extraction — but only if the three callers genuinely share the same responsibility. If they share the same *code* but different *responsibilities*, leave it.

### 3. File size watchlist

Maintain a watchlist, not a rulebook. Files grow for good reasons — the question is whether growth is cohesive or sprawling.

**Thresholds (calibrate per project and language — verbose languages run longer):**
- Over 400 lines: watch
- Over 600 lines: investigate cohesion
- Over 900 lines: plan a split if a fourth concern lands

**What to look for in large files:**
- Does the file do one thing or several? A single-concern 800-line file is healthier than a multi-concern 400-line file.
- If concerns are separable, what's the natural split? (e.g., a file that owns both schema validation and IO can split along that seam)
- Is there a "near split" threshold — one more feature/concept and it must split?

**Don't split prematurely.** Splitting for its own sake creates more imports, more places to look, and artificial boundaries.

### 4. Vestigial references

After a feature removal or major refactor, grep for old concept names. They linger in:
- Docstrings and comments
- Export lists / barrel files / package indexes
- Test names
- Doc pages
- Re-exports from package entry points

**The bar:** after removing a feature, grep for its distinctive terms (the old type names, env vars, config keys, route prefixes). All should return zero. *Example from the source project:* after removing an in-run compaction feature, `history_processor`, `InRunCompaction`, `IN_RUN_COMPACTION`, `restore_in_run` all returned zero; after a provider migration, `GitHubProvider`, `GITHUB_API_KEY`, `github:` all returned zero. Zero is the bar — adapt the terms to your removal.

## The Ritual

### Step 0: Detect the codebase shape

Before running anything, determine:
- **Source vs. test layout** — common roots: `src/`, `lib/`, `app/`, `internal/`, `pkg/`, `cmd/`; tests in `tests/`, `test/`, `spec/`, `__tests__/`, or `*_test.*` / `*.test.*` / `*.spec.*` siblings.
- **Primary language(s) and extensions** — e.g. `*.py`, `*.go`, `*.ts`/`*.tsx`, `*.rs`, `*.java`, `*.rb`. A repo can be multi-language; report each significant language separately.
- **What to exclude** — vendored deps, generated code, build output (`node_modules/`, `vendor/`, `dist/`, `build/`, `target/`, `.venv/`), respecting `.gitignore`.

Everything below uses `EXT` (the language's source extension) and the detected source/test roots. Run per language if the repo is polyglot.

### Step 1: Line-count report

Generic form (substitute the detected roots and extension; exclude vendored/generated paths):

```
# largest source files
git ls-files '<src-root>/**/*.EXT' | xargs wc -l | sort -rn | head -30
# total source / total tests
git ls-files '<src-root>/**/*.EXT' | xargs wc -l | tail -1
git ls-files '<test-root>/**/*.EXT' | xargs wc -l | tail -1
```

(`git ls-files` keeps `.gitignore`d build artifacts out automatically. Fall back to `find ... -name '*.EXT'` with explicit `-not -path` excludes if not a git repo.)

Report:
- Total source lines
- Total test lines
- Test:code ratio (healthy band ~1.5:1 to 2.5:1; calibrate — some ecosystems run lower)
- Top 10–15 largest files with deltas since last check

### Step 2: File size watchlist

Identify files above the watch threshold. For each, note:
- Current size and delta from last review
- Primary concern(s) the file owns
- Whether it's approaching a split threshold

### Step 3: Dead code scan

For each module that recently changed:
- List its public symbols (use the per-language table above)
- Grep each across the source and test roots
- Flag any with zero or only-self references
- Prefer the language's own tooling when available (e.g. unused-symbol linters, `ts-prune`, `deadcode`, `vulture`, `cargo +nightly udeps`, compiler `-Wunused`) and treat this manual pass as the backstop

### Step 4: Duplication pass

- Grep for suspicious repeated constructs (a recurring error message + similar surrounding context, near-identical helper signatures across files)
- For each candidate, apply the duplication judgment filter before recommending extraction

### Step 5: Vestigial reference check

- If a recent commit removed a feature, grep for its distinctive terms
- Report any leftover references in source, tests, docs, and re-exports

### Step 6: Verdict

Summarize in a table:

| Finding | Severity | Action |
|---|---|---|
| Dead symbol X | Low | Delete when convenient |
| File Y at N lines | Watch | Monitor for split trigger |
| Vestigial ref in Z | Low | Remove in next cleanup |

**Always end with the headline** — is the codebase healthier or noisier than last check? Growth is fine if it's cohesive. Growth with dead code and stale references is rot.

## Antipatterns to Avoid

### Don't flag churn as rot

If a file is growing because it's being actively developed, that's not bloat — that's work. Rot is growth that isn't connected to value.

### Don't pile up findings

A health check with 30 items becomes noise. Surface the 3–5 findings that actually matter. Note the rest as "watch items" that may become findings next time.

### Don't mistake test duplication for production bloat

Test files naturally duplicate setup scaffolding. Evaluate test duplication separately from production duplication — the extraction bar is higher for tests because test clarity beats test DRY.

### Don't recommend splits without a natural seam

If you can't name the two concerns that would split, don't recommend the split. Wait for the next feature to clarify the seam.

## Calibration

The health baseline should be established from the codebase's own history, not absolute numbers:
- What was the test:code ratio at past review points?
- What are the largest files and are they growing?
- What patterns repeatedly accumulate (e.g., helper duplication across test files)?

If a codebase starts healthy and stays in the same shape over time, the ritual is working.

## Tone

Be direct. Call out real findings, not hypothetical risks. When there's nothing wrong, say the codebase is healthy and be done. A health check that finds nothing is a valid health check — don't manufacture findings to justify the ritual.

When something is wrong, say exactly what and why, with file paths and line numbers. No hedging. The user can decide the priority.
