---
name: video-to-skill
description: Turn a TikTok, YouTube, Reel or local video into a reusable Claude skill (SKILL.md). Use when Jesse shares a video link and says "learn this", "take the skills from this", "turn this into a skill", or sends tutorial/how-to links to learn from. Watches the video with the /watch plugin, extracts the method, and saves a practical skill, not a summary.
---

# Video → Skill

Source: Ben Gusberg (TikTok, "Turn YouTube videos into Claude Skills"). His core prompt, adapted:

> Analyze this video: [URL]. Use the /watch skill to extract its transcript and visual frames. Cross-check both, then turn the core principles, methods and workflows into a reusable Claude skill with activation rules, step-by-step instructions, best practices, common mistakes and quality checks. Don't just summarize: create a practical skill saved as a SKILL.md file.

## When to use
- Jesse pastes one or more video links and wants Claude to "learn" from them.
- Topics that fit: video editing, sales/outreach, local SEO, GBP, social content, ads, Claude/AI workflows.

## Steps
1. **Watch each video** with the `watch` plugin (`/watch:watch <url>`), local engine.
   - TikTok needs `www.tiktok.com` plus its video CDN hosts allowed in the cloud environment, and `yt-dlp[default,curl-cffi]`.
   - Run with `--resolution 1024` so on-screen text is readable.
   - If there are no captions and no transcription backend, say so: evidence is frames + burned-in subtitles only.
   - Long uniform-sampled videos: tile frames into 2x2 contact sheets with ffmpeg `xstack` to save tokens.
2. **Cross-check** speech (captions/transcript) against visuals. Note anything hidden (blurred repo names, "link in bio") rather than guessing.
3. **Decide what's a skill.** A skill is a repeatable method. A list of tools is a reference: write it as a "when to reach for X" guide, not fake steps.
4. **Filter for Jesse's business** (solo agency, Piedmont Triad, trades + wellness clients):
   - Never turn anything into AI-generated video/B-roll ideas. Real on-site footage only, unless Jesse asks.
   - Prefer what saves time or helps land monthly retainers.
5. **Write the SKILL.md** in `.claude/skills/<kebab-name>/SKILL.md` with:
   - Frontmatter: `name`, `description` (what + when to trigger, specific trigger phrases).
   - Source credit (creator + video).
   - When to use / when not to.
   - Step-by-step instructions.
   - Best practices, common mistakes, quality checks.
6. **Commit and push** to the working branch so the skill survives the cloud session. Tell Jesse what was created, in a short table.
7. **Don't install tools or sign up for services** a video recommends without asking Jesse first.

## Quality checks
- Could Claude follow this skill cold, with no access to the video? If not, add the missing steps.
- Is every claim actually in the video (or clearly marked as Claude's addition)?
- Is it tailored to Jesse's agency, not generic?
- Description has clear trigger words so it activates at the right time.

## Common mistakes
- Writing a summary instead of a procedure.
- Inventing tool names or URLs the video blurred out.
- Skipping the "not for Jesse" filter (AI video, enterprise-only tools).
