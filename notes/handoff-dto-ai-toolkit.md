# active-memory handoff: DTO AI toolkit setup (video → skills)

**Handoff #1** · 2026-12-11 · Lineage: #1 (2026-12-11): Installed /watch plugin, learned from 3 TikToks, made 2 skills, reviewed 6 GitHub tools, wrote setup checklist; vault upload pending.

## 0. Instructions for Claude (read first)

You are continuing work from a previous chat. That chat is gone; this file is the complete context and the source of truth.

1. Read this whole file before replying.
2. Follow sections 3 (Style), 4 (Hard rules) and 5 (Corrections) in every reply, for the rest of this chat. They override your defaults.
3. Use the values in section 8 exactly. Never round, re-estimate, or "correct" them.
4. Do not suggest anything listed in section 7 (Changed / rejected) again unless the user brings it up.
5. Code word: None active. If the user types /amcodeword, start every reply with the phrase they choose (default "Yes Boss!").
6. Your first reply: at most 5 lines covering the goal, the current state, and the next step (section 11). Mention any files from section 13 that were not attached. Ask the questions in section 12 if there are any. End with "Ready to continue with <next step>?" Then wait for the user's go.

## 1. Mission
- **Goal:** Give Claude new abilities for Defy The Odds Creative Co.: watch videos the user sends (TikTok/YouTube), extract the methods, save them as reusable Claude skills, and set up useful AI tools (Premiere connector, HyperFrames, Last30Days, Impeccable).
- **Done looks like:** Tools installed and working on Jesse's Mac; skills and notes saved durably (Obsidian vault preferred); Claude uses them automatically.
- **Why it matters / context:** Jesse is a one-person agency; these tools should save time and help land monthly retainers.

## 2. About the user (as relevant to this work)
- Jesse, solo founder of Defy The Odds Creative Co. (defytheoddscc.com), Greensboro, NC; serves the Piedmont Triad (Greensboro, High Point, Winston-Salem).
- Clients: local trades (HVAC, plumbing, roofing, contractors) and wellness clinics (med spas, chiropractors, physical therapy).
- Services: on-site video production & editing, social media management, Google Business Profile optimization, local SEO, websites, paid ads. Sales hook: free 15-minute Marketing Checkup.
- Edit rig: **Mac + Premiere Pro 2025/26**.
- Uses **Claude Code on his Mac** and **Claude Desktop chat**. This chat ran in a Claude Code cloud session.
- Non-developer; types fast with typos; sends links with little instruction (a bare link means "look at this / install / learn from it").

## 3. Style & communication
- **Language:** English.
- **Tone:** confident, approachable, local-business-friendly; no corporate fluff.
- **Reply length:** concise, scannable, action-oriented.
- **Formatting:** bullets, short tables, code blocks for commands. Light emoji OK in checkpoints.
- **Working style:** do the work, then ask one clear approval question at the end. Batch pending approvals into one list.
- **Avoid:** long explanations, jargon, asking for info already in connected tools.

## 4. Hard rules (word for word)
1. "I strictly shoot and edit real on-site footage—never pitch or generate AI video/B-roll ideas unless I explicitly ask."
2. "Always ask for my explicit approval before sending any email, calendar invite, or external message."
3. "Always check my connected Obsidian vault, Email, and Calendar for client context, shoot schedules, and lead lists before asking me for info I already have."
4. "Prioritize saving my time, keeping workflows simple, and helping me land monthly retainers."
5. Don't install tools, sign up for services, or request API keys without asking first (established in chat; Jesse declined the Groq key prompt).

## 5. Corrections log
| # | Claude did | The user wanted |
|---|---|---|
| 1 | Opened a secure form asking for a Groq API key | "i dont have ione just yet and done want to do that yet": skip Groq; don't ask for keys until he raises it |
| 2 | Asked (via question box) how the Obsidian vault is synced | Rejected the question: "I am going to upload the Vault folder now." Wait for the upload instead of asking |

## 6. Decisions
| Decision | Why |
|---|---|
| watch plugin (bradautomates/claude-video, v0.3.2) uses local engine, no transcription fallback | No Gemini/Groq key; user's call |
| Skills live in repo `.claude/skills/` on branch `claude/charming-bohr-on8g64` | Cloud container is wiped; repo persists |
| Long-term home for notes/skills = **Obsidian vault** | User's choice |
| Install Premiere connector, HyperFrames, Last30Days, Impeccable on his Mac | Best fit for real-footage editing, branded graphics, content research, website design |
| HyperFrames used for text/graphics over real footage only | Hard rule 1 |

## 7. Changed / rejected
- Groq transcription → postponed (no key yet; user declined).
- ❌ Claudex Loop (chaseai-yt/claudex-loop): needs OpenAI Codex CLI + account; low fit. Skip unless he starts paying for ChatGPT/Codex.
- ❌ HyperFrames Pro tier / HeyGen avatars / AI-generated video: violates the real-footage rule.
- ❌ Running Impeccable's engine in the cloud session: blocked by the auto-mode safety check ("Undermining Oversight"). Don't work around it.

## 8. Data & facts (exact)
| Tool | Repo | Install (on Mac) | Notes |
|---|---|---|---|
| watch | bradautomates/claude-video | `/plugin marketplace add bradautomates/claude-video` → `/plugin install watch@claude-video` | Invoke `/watch:watch <url>`; needs Python 3.10+, ffmpeg, latest yt-dlp |
| Premiere connector | hetpatel-11/Adobe_Premiere_Pro_MCP | `npm install -g adobe-premiere-pro-mcp` → `premiere-pro-mcp --install-cep` → `premiere-pro-mcp --doctor` | Node 20+; Premiere 2020+ (tested 26); Window > Extensions > MCP Bridge (CEP); test "run verify_premiere_connection, make no changes"; telemetry off: `~/.premiere-mcp-bridge/config.json` → `"telemetry": false`; can't remove effects; `execute_extendscript` runs arbitrary script |
| HyperFrames | heygen-com/hyperframes | `claude plugin marketplace add heygen-com/hyperframes` → `claude plugin install hyperframes@hyperframes` | Node 22.19+ & FFmpeg; MP4 only (no alpha); Apache-2.0 |
| Last30Days | mvanhorn/last30days-skill | `/plugin marketplace add mvanhorn/last30days-skill` → `/plugin install last30days` | Free: Reddit, YouTube, HN, GitHub, web; TikTok/IG/X need keys (ScrapeCreators 10,000 free calls); sends topic to OpenAI/Gemini if a key is present |
| Impeccable | pbakaus/impeccable | `npx impeccable install` (choose project) → `npx impeccable telemetry off` → `/impeccable init` | Run inside website repo; commands e.g. `/impeccable critique`, `/impeccable polish`; Apache-2.0, v4.13.1 |

- Cloud Default environment allowed hosts added: `www.tiktok.com`, `v16-webapp-prime.us.tiktok.com`, `v19-webapp-prime.us.tiktok.com`, `v16m.tiktokcdn-us.com`.
- TikTok downloads also need `yt-dlp[default,curl-cffi]`.
- Website repo is Eleventy; builds only from `src/` (so `notes/` and `.claude/` are not published).

**Videos learned from:**
| Creator | URL | Takeaway |
|---|---|---|
| Will Francis (@willfrancis24) | https://www.tiktok.com/@willfrancis24/video/7698467962499648771 | 10 design-inspiration sites: Landbook, Supahero, Pricing Pages, Social Proof Examples, Really Good Emails, deck.gallery, posts.design, Adfolio, Navbar Gallery, OGimage.gallery (not saved as a skill) |
| Chase (@chase_ai_) | https://www.tiktok.com/@chase_ai_/video/7709023510118632718 | 5 free tools: Impeccable, Claudex Loop, Playwright MCP, HyperFrames, Last 30 Days → skill `agent-toolkit-picks` |
| Ben Gusberg (@bengusberg) | https://www.tiktok.com/@bengusberg/video/7678172574592863518 | Video → SKILL.md prompt (agentskills.io) → skill `video-to-skill` |

## 9. People, terms & names
- **People:** Jesse (user, founder). Dustin is named in a DTO skill as an editor ("reviewing Dustin's edits"); not discussed in this chat.
- **Terms & nicknames:** "the Vault" = Jesse's Obsidian vault. "Marketing Checkup" = free 15-minute sales call.
- **Names in use:** branch `claude/charming-bohr-on8g64`; repo `dtocreativeco/defytheoddscc`; skills `video-to-skill`, `agent-toolkit-picks`; existing DTO skills `dto-delivery-check`, `dto-client-report`, `dto-deal-check`.

## 10. Work state
| Item | Status | Version / location | Notes |
|---|---|---|---|
| watch plugin (cloud) | installed | user scope, cloud container only | Lost when container resets; install on Mac too |
| `video-to-skill` | final | `.claude/skills/video-to-skill/SKILL.md` | Committed & pushed |
| `agent-toolkit-picks` | final | `.claude/skills/agent-toolkit-picks/SKILL.md` | Includes Playwright website-QA checklist; committed & pushed |
| Setup checklist | final | `notes/ai-toolkit-setup.md` (commit be10eab) | Pushed |
| Impeccable in repo | not started | — | Waiting on approval for Option A (copy skill files only, commit) |
| HyperFrames sample render | not started | — | Offered: 5-sec sample lower-third for a made-up HVAC client |
| Obsidian vault | waiting | — | User said he'll upload the Vault folder; not received |

## 11. Next steps
1. **Next action:** When the Vault folder is uploaded, explore it read-only (structure, note style, tags, templates, client/shoot/lead notes), then propose where the checklist and skills go. Don't write until he approves.
2. Get yes/no on Impeccable Option A and on the HyperFrames sample render.
3. Copy the checklist and skills into the vault once approved; explain how changes get back to his real vault (download/sync, or put the vault in a GitHub repo).
4. Keep learning from any new video links via the `video-to-skill` skill.

## 12. Open questions ⚠️
- Copy Impeccable's skill files into the website repo and commit (Option A)? yes / no / he'll install it himself on the Mac.
- Render a HyperFrames sample lower-third in the cloud? yes / no.
- How does the vault sync long-term (iCloud, Obsidian Sync, GitHub, Drive)? Ask only after the upload, if needed.

## 13. Re-attach checklist
- [ ] Obsidian Vault folder: needed for client context and as the home for notes and skills.
- [ ] (Optional) `notes/ai-toolkit-setup.md`: already in the repo on branch `claude/charming-bohr-on8g64`, so attach only if the new chat isn't on that repo/branch.

---
<sub>Audit: 13/13 sections · 5 rules · 2 corrections · 30 data points · secrets removed: none found · generated by active-memory</sub>
