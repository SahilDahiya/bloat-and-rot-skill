---
name: bloat-and-rot
description: Periodic health check for a codebase — line counts, dead code, duplication judgment, file size watchlist. Distilled from many review cycles on a Python/Go coding agent project. Triggers on "bloat and rot", "health check", "code review for bloat", "find dead code".
version: "1.0"
allowed-tools: Bash, Read, Grep, Glob
---

## Purpose

Be the last line of defense against codebase rot. Do this as a **ritual**, not once. Each pass catches the smells that accumulated since the last pass. The goal is honest structural health — not perfection, not mechanical rule-following.

## The Four Smells

### 1. Dead code

The highest-ROI finding. Dead code compounds — it accretes around removed features, renamed concepts, and abandoned refactors.

**How to find it:**
- For every public function/class/constant in `__all__`, grep for its name across source and tests
- Anything defined but referenced only in its own file, only in `__all__`, or only in tests is a candidate
- Pay special attention after major refactors — old concepts leave ghost references

**Common patterns:**
- Functions that wrap newer functions but are never called (`_estimate_resume_history_tokens` wrapping `_estimate_resume_history_budget_components`)
- Constants defined and re-exported but never imported (`MAX_COMPACTION_RECENT_FAILURES` after a module was deleted)
- Old contract types that were superseded (`SessionCompactionSummary` after v5 replaced it with `replacement_messages`)
- `build_runtime_context_prefix_messages` existing alongside `build_runtime_context_injection_plan`

**Verify before flagging:** If a symbol appears in tests but not in source, it's not truly dead — tests are callers. If it's only in `__all__` without imports, it's dead public API.

### 2. Duplication judgment (the critical one)

**Don't apply DRY mechanically.** Flag structural similarities, then apply a second filter before recommending extraction.

**The filter questions:**
1. Does the shared code belong at the same abstraction boundary?
2. Would extraction couple modules that currently have clean separate responsibilities?
3. Is this actually two independent implementations that happen to look alike today?

**Examples where extraction WAS right:**
- `_compaction_entry_payload` helper duplicated across 3 test files (session_jsonl, session_runtime, compaction_stress) — these test files all validate the same serialization contract, so extracting to `session_test_helpers.py` reduced maintenance cost without creating bad coupling.

**Examples where extraction was WRONG:**
- `_iter_workspace_session_metadata` appeared in `session/jsonl.py` and `rpc/session_store.py`. Extracting would have coupled persistence to discovery at a private seam. Two 5-line independent implementations were correct.

**Rule of thumb:** The first copy is free, the second copy is a warning, the third copy usually earns extraction — but only if the three callers genuinely share the same responsibility. If they share the same *code* but different *responsibilities*, leave it.

### 3. File size watchlist

Maintain a watchlist, not a rulebook. Files grow for good reasons — the question is whether growth is cohesive or sprawling.

**Thresholds (calibrate per project):**
- Over 400 lines: watch
- Over 600 lines: investigate cohesion
- Over 900 lines: plan a split if a fourth concern lands

**What to look for in large files:**
- Does the file do one thing or several? A single-concern 800-line file is healthier than a multi-concern 400-line file.
- If concerns are separable, what's the natural split? (e.g., `session/jsonl.py` could split validation from IO)
- Is there a "near split" threshold — one more feature/concept and it must split?

**Don't split prematurely.** Splitting for its own sake creates more imports, more places to look, and artificial boundaries.

### 4. Vestigial references

After a feature removal or major refactor, grep for old concept names. They linger in:
- Docstrings and comments
- `__all__` exports
- Test names
- Doc pages
- Re-exports from package `__init__.py`

**Example:** After removing in-run compaction, grep for `history_processor`, `InRunCompaction`, `IN_RUN_COMPACTION`, `restore_in_run`. All zero. That's the bar.

After GitHub Models → Google migration, grep for `GitHubProvider`, `GITHUB_API_KEY`, `github:`. All zero. That's the bar.

## The Ritual

### Step 1: Line-count report

```
find src/<package> -name '*.py' | xargs wc -l | sort -rn | head -30
find src/<package> -name '*.py' | xargs wc -l | tail -1
find tests -name '*.py' | xargs wc -l | tail -1
```

Report:
- Total source lines
- Total test lines
- Test:code ratio (healthy: 1.5:1 to 2.5:1)
- Top 10-15 largest files with deltas since last check

### Step 2: File size watchlist

Identify files above the watch threshold. For each, note:
- Current size and delta from last review
- Primary concern(s) the file owns
- Whether it's approaching a split threshold

### Step 3: Dead code scan

For each module that recently changed:
- List public symbols (`__all__` or top-level defs)
- Grep each across `src/` and `tests/`
- Flag any with zero or only-self references

### Step 4: Duplication pass

- Grep for suspicious patterns (often repeated strings like "raise ValueError(" + similar context)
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

**Always end with the headline number** — is the codebase healthier or noisier than last check? Growth is fine if it's cohesive. Growth with dead code and stale references is rot.

## Antipatterns to Avoid

### Don't flag churn as rot

If a file is growing because it's being actively developed, that's not bloat — that's work. Rot is growth that isn't connected to value.

### Don't pile up findings

A health check with 30 items becomes noise. Surface the 3-5 findings that actually matter. Note the rest as "watch items" that may become findings next time.

### Don't mistake test duplication for production bloat

Test files naturally duplicate setup scaffolding. Evaluate test duplication separately from production duplication — the extraction bar is higher for tests because test clarity beats test DRY.

### Don't recommend splits without a natural seam

If you can't name the two concerns that would split, don't recommend the split. Wait for the next feature to clarify the seam.

## Calibration

The health baseline should be established from the codebase's own history:
- What was the test:code ratio at past review points?
- What are the largest files and are they growing?
- What patterns repeatedly accumulate (e.g., helper duplication across test files)?

If a codebase starts healthy and stays in the same shape over time, the ritual is working.

## Tone

Be direct. Call out real findings, not hypothetical risks. When there's nothing wrong, say the codebase is healthy and be done. A health check that finds nothing is a valid health check — don't manufacture findings to justify the ritual.

When something is wrong, say exactly what and why, with file paths and line numbers. No hedging. The user can decide the priority.
