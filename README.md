# nonbot

A Discord moderation and utility bot for a friend group's server, with an AI chat character ("Yuki") built on the Claude API. About 5,200 lines of Python (discord.py). The bot is `regexbot.py`; the AI character lives in `yuki.py`, which `regexbot.py` loads at startup.

> **Portfolio piece, not a product.** I'm only putting this here to document the project for my portfolio. It was built for one friend group's server, it isn't maintained for anyone else, and I don't expect anyone to actually run it. There's no support, and this snapshot lags behind the copy I run.

## How it was made

This is an **agentic AI project**. The code was written by Claude (Anthropic's AI) working as a coding agent in Claude Code, at my direction. My part was the product and operations side:

- deciding what the bot should do and writing the feature requests,
- running it 24/7 on my own PC against a real server and reporting bugs back from live use,
- making the design calls: privacy rules (each server's logs stay in that server, a local model screens personal data before the AI can see it), cost limits for the paid API, and moderation policy,
- setting up the infrastructure: Discord application, Claude API account, local Ollama model.

What I learned from it is how to scope, direct, test and review work done by an AI agent over a few weeks of iteration, not how to hand-write every line.

## Development timeline

Built over December 2026, mostly in full-day sessions. The repo is a single snapshot, so this section stands in for the commit history.

Development ran alongside live use: the bot ran 24/7 in active servers, and I tuned it through periods of heavy use, often several changes a day. The table covers the main milestones.

| Date | What changed and why |
|---|---|
| Dec 1 | First version: regex word filter that deletes matching messages. |
| Dec 2–6 | Full server logger (edits, deletes with re-posted attachments, roles, voice). Auto-role on join. After the bot joined more servers, added a privacy rule: each server's logs stay in that server. |
| Dec 5–12 | Moderation rework from real incidents: replaced per-user exemptions with a filter-immune role and added `/speak` with flagged-text auto-delete. |
| Dec 18 | `/download` for TikTok and X links (yt-dlp, Chrome impersonation, cookie handling). Silent purge command for mods. |
| Dec 22–23 | Planned the AI character on a local Ollama model, then moved it to the Claude API (Haiku). Built per-person memory, a closeness score that gates what she shares, structured JSON output, and a local model that screens personal data out of the phone and PC activity feeds before the AI sees them. |
| Dec 23–24 | Switched to Sonnet because Haiku replies came out long and stiff. Added prompt caching, hourly caps and a per-reply cost readout (about 0.6¢ a reply). |
| Dec 25 | Hybrid routing: Sonnet for close users, Haiku for everyone else, to cut cost without losing quality where it mattered. |
| Dec 26 | Ran an overnight replay lab: 38 real messages, several prompt variants, a hard $3 API budget ($0.75 spent). Measured repetition and filler habits, then shipped an anti-repetition layer and code-side cleanup. |
| Dec 26 | Debugged 5–17 s reply stalls with per-step timing logs. The cause was a slow first library import blocking the event loop after each restart; fixed by preloading it. Moved the AI code into its own module, turned on SQLite WAL. |
| Dec 27–30 | Tuning from live use: follow-up context for short replies, reply-to-reply handling, owner commands for locks and cooldowns. Published this sanitized copy. |

## Features

**Moderation**
- Regex word filter with look-alike character and symbol-spacing detection, filter-immune role.
- Full server logger (edits, deletes with re-posted attachments, roles, channels, invites, voice, reactions) with a per-server privacy check.
- Mod tools: silent purge by word, timed cleanup of old messages.
- `/speak`, `/reply`, `/edit`, `/delete`: talk through the bot, with flagged text auto-deleted.

**Utilities**
- `/download` for TikTok, X and other links yt-dlp supports (Chrome impersonation for TikTok).
- Activity and command logs written as HTML pages.

**AI character (Claude API)**
- Replies when pinged, replied to, or named; per-person memory and a closeness score that gates what she shares.
- Model routing (Claude Sonnet for longer or closer conversations, Haiku for everyday chat), prompt caching, hourly and per-user caps, and a console cost readout per reply.
- Anti-repetition layer: tracks words, openers and emoticons she has been overusing and steers both models away from them, plus a cheap code-side cleanup of filler habits.
- Structured JSON output (reply, memory updates, mood, optional reaction gif) and image input.
- Optional feeds of the owner's own phone and PC activity, screened first by a local Ollama model so passwords, locations and other people's messages never reach the AI.

## Setup

1. Python 3.11+, then `pip install -r requirements.txt`.
2. Set `DISCORD_TOKEN` in your environment. For the AI, sign in to the Claude API (`ANTHROPIC_API_KEY`).
3. Fill in the server, channel and role IDs at the top of `regexbot.py` (they are `0` placeholders in this repo).
4. Optional: copy `ai/personality.example.txt` to `ai/personality.txt`; run Ollama locally for the screening step.
5. `python regexbot.py`

The PC activity feed uses Windows APIs and only runs on Windows.

## Note

IDs, the token, the database, logs, cookies and the AI's memory files are not in this repository.
