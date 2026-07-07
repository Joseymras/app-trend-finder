---
name: app-trend-finder
description: Use this skill whenever the user wants a mobile app idea likely to get many downloads, asks "what app should I build to trend on the App Store / Google Play", wants to know what apps or app categories are most requested right now, or wants help picking a high-download-potential app concept before building it. Combines live research (App Store/Google Play charts, Reddit/App Store review requests, Product Hunt, app-idea subreddits) with a download-growth pattern checklist to produce a ranked list of app niche ideas plus one fully fleshed-out app concept (name, positioning, feature list, ASO keywords, monetization model). Trigger for requests like "give me an app idea that will get downloads", "what's trending on the App Store right now", "what apps are people asking for that don't exist yet". Do NOT trigger for general coding/build help when the user already has a fixed app concept and just wants it built.
---

# App Trend Finder

Helps pick a mobile app niche with a realistically higher chance of getting downloads — grounded in current data, not guesswork. **Be upfront with the user: nothing "guarantees" downloads.** ASO, timing, a viral hook, and paid UA budget matter as much as the idea itself. This skill improves the odds by pattern-matching against what's actually working right now; frame output that way, don't oversell it.

## Workflow

### Step 1: Calibrate with the user (skip if they already gave specifics — 1 question max)
- iOS, Android, or both?
- Any domain preference (utility, AI, finance/fintech, health, social, games — or no preference)?
- Building it themselves (native/Flutter/React Native) or generating a spec for a builder tool (Lovable/Bolt/Claude Code as a PWA)?
- If relevant to their market: global app store or a specific region (e.g. Kenya/African market — given the person's existing pattern of M-Pesa/Paystack-integrated tools)? Only ask this if it's genuinely ambiguous, don't assume.

### Step 2: Live research (every time — charts move weekly, don't rely on memory)
Run several searches:
- `web_search: top trending app store charts this week`
- `web_search: top Google Play apps this week [domain if given]`
- `web_search: reddit app idea request [domain]` (people asking "does an app like X exist")
- `web_search: product hunt mobile app [domain] this month`
- `web_search: app store "wish there was an app" [domain]` — surfaces unmet-demand threads
- Optionally `web_fetch` a charts page (apps.apple.com/us/charts, or a search result URL) if accessible

Look for **patterns, not just individual apps**: which categories keep reappearing (e.g. "AI companion/utility wrapper," "finance tracker for X market," "habit/wellness micro-app," "niche marketplace app"). A category showing up across multiple independent sources this week/month is a stronger signal than one viral app.

Also explicitly search for **unmet demand** — people publicly asking for an app that doesn't exist is often a better signal than copying an existing chart-topper (which is already saturated). Reddit threads, App Store review requests ("wish this had X"), and Product Hunt comment sections are good sources for this.

### Step 3: Apply the pattern checklist
Read `references/download_patterns.md` for the evergreen traits that correlate with fast download growth (single clear use-case in the icon/screenshot, frictionless first-run, viral share loop, ASO-friendly name, freemium hook, etc.). Cross-reference findings from Step 2 — niches satisfying several traits AND showing current demand signal are the best candidates.

### Step 4: Produce the output
Always both parts:

**A. Ranked shortlist (3-5 niche ideas)**
For each: one-line concept, evidence it's in-demand right now (cite what you found), which download-pattern traits it satisfies, and a competition/risk note (e.g. "App Store has 12 similar apps already" vs "underserved — no dedicated app found").

**B. One fleshed-out concept** (pick the strongest, or let user choose from the shortlist first)
- App name + one-line App Store subtitle
- Positioning pitch (the hook a screenshot/icon needs to sell in under 2 seconds)
- Core feature list (MVP scope — 3-5 features, not a wishlist)
- ASO basics: suggested title/keyword field ideas, category placement
- Monetization model (freemium/subscription/one-time/ads) with reasoning for why that model fits this niche
- Launch plan: which channel first (Product Hunt / relevant subreddit / TikTok demo / App Store "New Apps We Love" pitch), and what the first-week goal should be (reviews > raw downloads early on, since ratings gate future App Store visibility)
- Honest caveat: what could stop this from getting traction (crowded category, needs a paid UA budget, platform review risk, etc.)

If the user's own context (Kenya/African-market work, Paystack/M-Pesa integration pattern, Lovable/Bolt/Claude Code build workflow) makes a niche unusually easy for them to execute, note it — but don't force a regional angle onto ideas where it doesn't fit; a lot of global app-download trends have nothing to do with that and forcing it would be worse advice.

### Step 5: Offer next step
Ask if they want this turned into a Lovable/Bolt/Claude Code build prompt, or want App Store copy (title/subtitle/description) drafted as an actual file.
