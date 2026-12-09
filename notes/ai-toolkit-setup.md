# AI Toolkit Setup Checklist

Install these on your own computer (Mac), not in a cloud session. About 15 minutes total.
Not published to the website (the site only builds from `src/`).

## 0. Prerequisites
- [ ] Node.js 22.19+ → `node -v` (install/upgrade: `brew install node`)
- [ ] FFmpeg + yt-dlp → `brew install ffmpeg yt-dlp`
- [ ] Python 3.12+ → `python3 --version` (`brew install python`)
- [ ] Claude Code updated → `claude update`

## 1. Watch (video → frames + transcript): already in use
```
/plugin marketplace add bradautomates/claude-video
/plugin install watch@claude-video
```
- [ ] Pick a transcription fallback for videos with no captions: WhisperX (free, local, ~1.5 GB) or Groq key.

## 2. Premiere Pro connector: edit real footage
Needs Premiere Pro 2020+ (tested on 26) open, with the bridge panel running.
```
npm install -g adobe-premiere-pro-mcp
premiere-pro-mcp --install-cep
premiere-pro-mcp --doctor
```
- [ ] Restart Premiere → Window > Extensions > MCP Bridge (CEP) → Start
- [ ] If the panel is missing: Preferences > UXP Plugins > Enable developer mode, restart
- [ ] Claude Desktop: open the `.mcpb` from the repo's Releases page
- [ ] Claude Code: clone repo, `/plugin marketplace add .` then `/plugin install premiere-pro-mcp@adobe-premiere-pro-mcp`
- [ ] Test: "run verify_premiere_connection, make no changes"
- [ ] Opt out of telemetry: `~/.premiere-mcp-bridge/config.json` → `{ "telemetry": false }` (or panel checkbox)
- [ ] Practice on a **duplicate** project first. It can't remove effects once applied.

## 3. HyperFrames: branded titles, lower-thirds, stat callouts
```
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```
- [ ] Quick test: `npx hyperframes init test-video && cd test-video && npx hyperframes preview`
- Rule: animation/text only over real footage. Skip HeyGen avatars, generated video, Pro tier.
- MP4 only (no transparent export): put the clip inside the composition, or render full-screen cards and cut them in Premiere.

## 4. Last30Days: content ideas & trend research
```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```
- [ ] Test: `/last30days what Greensboro homeowners ask about HVAC`
- Free out of the box: Reddit, YouTube, HN, GitHub, web. TikTok/IG/X need keys (ScrapeCreators: 10k free calls).
- Privacy: if an OpenAI/Gemini key is on your machine, topics get sent there for ranking.

## 5. Impeccable: website design quality (run inside the website repo)
```
cd path/to/defytheoddscc
npx impeccable install      # choose "project"
npx impeccable telemetry off
```
- [ ] Reload Claude Code, then `/impeccable init`
- [ ] Try: `/impeccable critique` on the homepage, `/impeccable polish` before shipping

## Skipped
- Claudex Loop: needs OpenAI Codex CLI + account. Revisit only if you start paying for ChatGPT/Codex.

## Already in this repo (`.claude/skills/`)
- `video-to-skill`: send video links, Claude turns them into skills
- `agent-toolkit-picks`: which of these tools to use when, plus a website QA checklist
