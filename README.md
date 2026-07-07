# app-trend-finder

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that helps you pick a mobile app niche with a realistically higher chance of getting downloads — grounded in live research, not guesswork.

## What it does

When triggered inside Claude, this skill:

1. **Researches live** — pulls current App Store / Google Play chart signals, Reddit and App Store review "unmet demand" threads, and Product Hunt mobile launches (never relies on stale training data, since charts shift weekly).
2. **Scores against a pattern checklist** — cross-references what's currently in-demand against an evergreen list of traits that correlate with fast download growth (one-sentence positioning, zero-friction first run, built-in share loop, ASO-friendly naming, freemium-not-paywall-first, etc.).
3. **Outputs two things, every time:**
   - A ranked shortlist (3–5 niche ideas) with evidence and competition notes
   - One fully fleshed-out concept: app name, positioning pitch, MVP feature list, ASO keyword ideas, monetization model, and a launch plan

It explicitly avoids overpromising: **nothing guarantees downloads.** ASO, timing, a viral hook, and paid user-acquisition budget all matter as much as the idea. This skill improves your odds with data — it doesn't sell certainty.

## Installation

**Claude.ai / Claude apps:** Download [`app-trend-finder.skill`](./app-trend-finder.skill) from this repo and upload it via Settings → Capabilities → Skills. Click **Save skill** to install.

**Claude Code / Cowork:** Copy the `app-trend-finder/` folder into your skills directory (e.g. `~/.claude/skills/` or your project's `.claude/skills/`).

## Usage

Just ask, e.g.:

- "Give me a mobile app idea that will get a lot of downloads"
- "What's trending on the App Store right now that I could build a version of?"
- "What apps are people asking for that don't exist yet, in the fintech space?"

Claude will do the research, apply the checklist, and hand you a shortlist plus one ready-to-build concept.

## Structure

```
app-trend-finder/
├── SKILL.md                          # Main skill definition (triggers + workflow)
└── references/
    └── download_patterns.md          # Evergreen download-growth pattern checklist
```

## Related

See also [`github-trend-finder`](https://github.com/YOUR_USERNAME/github-trend-finder) — the same approach applied to picking GitHub repo niches instead of mobile apps.

## License

MIT — see [LICENSE](./LICENSE).
