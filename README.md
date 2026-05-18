# bloat-and-rot

A periodic, **language-agnostic** codebase health-check skill for AI coding agents
(Claude Code and other [`SKILL.md`](https://www.skills.sh/)-compatible agents).

It runs as a **ritual, not a one-off**: each pass catches the structural smells that
accumulated since the last one — without manufacturing findings to justify itself.
The skill detects the codebase's language and layout first, then adapts its commands
and its definition of "public symbol" per language (Python, Go, JS/TS, Rust, Java,
Ruby, …).

## What it checks

1. **Dead code** — public/exported symbols referenced only in their own file, only in the export list, or only in tests.
2. **Duplication judgment** — flags structural similarity, then applies a second filter (same abstraction boundary? clean responsibilities? genuinely independent?) before recommending extraction. No mechanical DRY.
3. **File size watchlist** — calibrated thresholds, cohesion over line count, no premature splits.
4. **Vestigial references** — leftover names in comments, export lists, test names, and docs after a feature removal or migration.

It ends with a verdict table and a single headline number: is the codebase healthier or noisier than last check?

## Install

With the [`skills`](https://www.skills.sh/) CLI:

```bash
npx skills add SahilDahiya/bloat-and-rot-skill
```

Or drop `SKILL.md` into your agent's skills directory manually
(e.g. `~/.claude/skills/bloat-and-rot/SKILL.md`).

## Use

Trigger it in your agent with any of:

> bloat and rot · health check · code review for bloat · find dead code

## Notes

The methodology was distilled from many review cycles on a Python/Go coding-agent
codebase, but the skill itself is language-neutral — the concrete code names in
`SKILL.md` are **labeled provenance examples** illustrating each pattern, not things
to grep for. Thresholds (line counts, test:code ratio) are meant to be **calibrated
per project** from its own history — see the *Calibration* section in `SKILL.md`.

## License

MIT
