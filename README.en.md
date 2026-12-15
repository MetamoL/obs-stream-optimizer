[日本語](README.md) | [English](README.en.md)

# obs-stream-optimizer

An AI agent skill for OBS Studio streamers to safely diagnose and optimize **video quality & encoding, mic/game audio balance, lag/dropped-frame isolation, and stream safety** through real measurements and natural conversation.

Beyond matching resolution, bitrate, and encoder settings to your platform (Twitch / YouTube / multistream), GPU, and upload bandwidth, it guides a **15–30 second test recording and measures actual audio levels (Integrated LUFS / peak dBFS / noise floor)** to dial in a mix tailored to your voice and room.

> **Recommended environment**: **Google Antigravity (plans with Gemini 4 Neon)**  
> Also works with local terminal-capable AI agents such as Claude Code, Codex CLI, or T3 Code.  
> *Note: Standard browser chat interfaces (web Gemini / ChatGPT, etc.) cannot inspect your local OBS configuration or test recordings.*

---

## Quickest Way to Use (Just Paste the URL)

You don't even have to install the skill first. Open a local AI agent (such as Google Antigravity) and paste these two lines:

```text
https://github.com/MetamoL/obs-stream-optimizer
Read the skill in this repository, then diagnose and optimize my OBS Studio setup.
```

You can also ask about a specific issue in plain language:

- `Read https://github.com/MetamoL/obs-stream-optimizer and optimize my video, recording, and replay buffer settings for Twitch.`
- `Read https://github.com/MetamoL/obs-stream-optimizer and fix the balance between my microphone and game audio.`
- `Read https://github.com/MetamoL/obs-stream-optimizer and diagnose why my stream is stuttering or dropping frames.`
- `Read https://github.com/MetamoL/obs-stream-optimizer and help me set up a Twitch VOD track (no BGM) and a panic mute scene.`

*Note: Your AI agent needs access to fetch public GitHub pages and must be running locally on the machine with OBS installed. If your agent cannot fetch URLs directly, clone the repo locally using the instructions below and open the folder.*

> **Built for stream safety (stream-key protection & rollback data)**  
> - **Never reads or outputs secrets**: Stream keys (`service.json`), OAuth tokens inside `basic.ini`, and browser-source URLs (chat/alerts) are strictly excluded via allowlist-only local extraction.  
> - **Phase 1 is read-only diagnosis**: No OBS settings are changed without approval. Only the numbered items you approve are applied in Phase 2 — **after confirming OBS is closed and saving rollback data to a non-cloud-synced local folder**.  
> - Keep your AI tool's command auto-approval OFF so you can review actions as you go.

---

## What It Covers (3 Areas)

| Area | Key Checks & Optimizations |
| :--- | :--- |
| **1. Video, Encoding & Recording Split** | Platform-tailored resolution & bitrate (Twitch 936p60 / 1080p60, YouTube 1440p60 AV1/HEVC/H.264, multistream bandwidth accounting), GPU encoder tuning (NVENC / AV1 / AMD AMF / QSV, Look-ahead OFF for gaming), Game Capture FPS cap, Hybrid MP4 + CQP/ICQ recording & replay buffer separation. |
| **2. Audio Chain, Measured Mix & VOD Track** | 48 kHz alignment for OBS audio devices, mic filter chain (EQ/HPF, optional noise suppression, Expander, Compressor, Limiter), **15–30s test recording audio measurement (Integrated LUFS / True Peak dBTP / silent noise floor) for voice & game balance**, sidechain ducking, multi-track & Twitch VOD track (BGM excluded + monitor loopback prevention), webcam mic isolation, and application audio capture. |
| **3. Lag Isolation, Network, Camera & Safety** | 3-layer lag diagnosis from OBS logs/stats (**rendering lag vs encoding lag vs network drops**), OBS network optimizations, TCP pacing & dynamic bitrate (including protocol/delay prerequisites), webcam resolution/exposure/anti-flicker (50Hz/60Hz), and panic mute design via a nested audio scene + Cut override (Studio Mode aware). |

---

## Related Skill

If you also want to optimize your Windows PC itself (display, GPU drivers, Windows settings, network Ping isolation, and competitive in-game settings), pair it with the sibling skill:

- **[MetamoL/windows-pc-optimizer](https://github.com/MetamoL/windows-pc-optimizer)** — Windows PC diagnosis & optimization skill (everyday responsiveness, competitive gaming & network isolation)

---

## Installing as a Persistent Skill

If you want to keep the skill installed locally:

**Install via CLI (Antigravity / Claude Code / Codex, etc. — requires Node.js 22.20+)**
```bash
npx skills add MetamoL/obs-stream-optimizer
```
Follow the prompts to choose your target agent and skill *(add `-g` to install globally across all projects)*.

**Manual install**  
Clone this repository and copy `skills/obs-stream-optimizer/` into your agent's skills directory (for example `~/.gemini/config/skills/` for Antigravity, `~/.claude/skills/` for Claude Code, or `~/.agents/skills/` for Codex and compatible agents).

---

## Repository Structure

```text
obs-stream-optimizer/
├── README.md                                  # Japanese guide
├── README.en.md                               # English guide (this file)
├── LICENSE                                    # License Terms (Japanese authoritative + English summary)
├── .gitignore
├── .claude-plugin/plugin.json                 # Claude Code plugin manifest
└── skills/obs-stream-optimizer/
    ├── SKILL.md                               # Core skill (conversational flow + OBS safety guardrails)
    └── references/
        ├── video-encode.md                    # Platform × GPU × bandwidth, recording/replay split, game capture
        ├── audio-mix.md                       # 48kHz, mic chain, measured test-recording mix, VOD track
        ├── troubleshoot-safety.md             # 3-layer lag diagnosis, network tuning, camera, panic mute
        └── share-summary.md                   # Optional anonymized SNS share summary (only if requested)
```

*(The skill files are written in Japanese, which frontier AI agents such as Gemini 4 Neon, Claude, and Codex natively understand and apply in English or any other language you chat in.)*

> **For AI Agents**  
> When given this repository URL, read [`skills/obs-stream-optimizer/SKILL.md`](skills/obs-stream-optimizer/SKILL.md) first, then load only the relevant reference file(s) under [`skills/obs-stream-optimizer/references/`](skills/obs-stream-optimizer/references/) for the user's request. Respond in the user's language.

---

## Disclaimer & License

- Use this skill and apply settings changes at your own risk. Always verify the backup and restore instructions created before applying changes in Phase 2.
- See [`LICENSE`](LICENSE) for full terms (free for personal/business use and link sharing; redistribution, republishing, or selling this content is prohibited).
