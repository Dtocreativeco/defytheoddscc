---
name: agent-toolkit-picks
description: Reference for 5 free, open-source add-ons for Claude Code (Impeccable, Claudex Loop, Playwright MCP, HyperFrames, Last 30 Days) and when each fits Defy The Odds work. Use when building or redesigning a website, testing a client site in a browser, making motion text/caption graphics, researching what's trending, or when Jesse asks "what tool should I add to Claude".
---

# Agent toolkit picks

Source: Chase (@chase_ai_, TikTok), "5 free tools I'd install if I was starting Claude Code." The video blurs the repo names (links are in his description), so confirm the exact repo before installing. Always ask Jesse before installing anything.

| # | Tool | What it does (per video) | Fit for Jesse | Reach for it when |
|---|---|---|---|---|
| 1 | **Impeccable** (Apache-2.0) | "The design vocabulary for your coding agent." Stops generic "Build faster with AI" purple-gradient sites. | **High**: client websites + defytheoddscc.com | Building or restyling any site or landing page |
| 2 | **Claudex Loop** (MIT) | Plan review: Claude writes the plan, Codex reviews it, loop until solid. | Low: needs an OpenAI Codex setup | Big, risky code changes only |
| 3 | **Playwright MCP** (Apache-2.0) | Browser control: Claude clicks, fills forms, checks pages itself. | **High**: QA client sites | Checking a site before launch: mobile view, contact forms, click-to-call, booking links |
| 4 | **HyperFrames** (Apache-2.0) | "Write HTML. Render video. Built for agents." Animated scenes from HTML + GSAP; his whole video was built with it. | Medium: motion text only | Animated title cards, lower-thirds, stat callouts, caption overlays to layer on Jesse's **real footage**. Never AI-generated footage. |
| 5 | **Last 30 Days** (MIT) | Agent skill that researches any topic across the last 30 days. | Medium | Content ideas: what HVAC / med spa / chiro audiences are talking about this month |

## How to use this
1. Match the task to a row above. If nothing matches, don't push a tool.
2. Tell Jesse which tool would help and why, in one line, and ask before installing.
3. Prefer what's already available: Playwright + Chromium are pre-installed in cloud sessions, so browser QA can run without new installs (`require('playwright')`).

## Website QA checklist (Playwright, no install needed in cloud)
For a client or prospect site:
- Load on a phone viewport (e.g. iPhone 13) and desktop; screenshot both.
- Tap-to-call link works (`tel:`), phone number visible above the fold.
- Contact/booking form submits or at least validates; note broken ones (don't spam real forms).
- Load time feels slow? Note it.
- Google Business Profile link, reviews, service area mentioned (Greensboro / High Point / Winston-Salem).
- Output: short list of fixes, most important first. Great opener for the free 15-minute Marketing Checkup.

## Don'ts
- Don't use HyperFrames (or anything) to fake footage. Graphics on top of real shoots only.
- Don't guess repo URLs: the video hid them.
