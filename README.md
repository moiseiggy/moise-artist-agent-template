# 🎤 Your Artist Agent System

A ready-made AI team for your music career — a booking agent, a career manager, a songwriter, and a general assistant — that you set up once and then just talk to. Takes about 15 minutes.

## What you need first

1. **A laptop.**
2. **[VS Code](https://code.visualstudio.com)** — free, this is where you'll work.
3. **A Claude subscription that includes Claude Code** (Pro or Max) — at [claude.com](https://claude.com). The free plan doesn't include Claude Code, so you do need one of the paid tiers.

That's it. Nothing else to install ahead of time.

## Setup

**1. Download this repo.**
Click the green **Code** button near the top of this page → **Download ZIP** → unzip it anywhere on your computer (your Desktop is fine). If you already use git, `git clone` works too.

**2. Open the folder in VS Code.**
`File → Open Folder…` and select the unzipped folder.

**3. Install Claude Code and sign in.**
Inside VS Code, install the **Claude Code** extension and sign in with your subscription. (If you'd rather use the terminal version, that works too — either way, open a Claude Code chat inside this folder.)

**4. Paste the prompt below as your very first message.**
Copy everything in the box, paste it into Claude, hit enter.

## The prompt

```
I want to set up a personal AI agent system for my music career, modeled on a
multi-agent framework: one main Claude that orchestrates and delegates to
specialized sub-agents (booking, career management, creative writing, and a
general assistant).

Before building anything, interview me one topic at a time:
1. My artist name, location, and a one-line identity.
2. Genre/sound description, and 3-5 comparable artists.
3. Real stats only — streaming numbers, press features, notable performances.
   If I'm not sure of something, mark it TBD. Do not invent or estimate
   anything on my behalf.
4. My voice/tone for outreach and writing — words I use, words to avoid.
5. Where I want to track live outreach/press/bookings: offer me Notion (via
   the Notion connector) or Google Sheets/Drive (via a Google Workspace MCP
   connector), explain the tradeoff in 2-3 sentences, and set up whichever I
   pick.
6. Whether I want all four agents (booking, manager, writer, assistant) or a
   subset.

Once you have my answers, create in this project:
- CLAUDE.md at the project root, describing the agent system and naming my
  chosen tracker as the source of truth
- artist-reference.md with my bio/stats/voice as the one file every agent
  reads first
- .claude/agents/booking-agent.md, music-manager.md, music-writer.md,
  music-assistant.md — scoped to this project, each pointing to
  artist-reference.md with a relative path, each logging to my chosen
  tracker at the end of a session

Use the *.md.template files already in this folder as the shape to follow.

Do not invent any biographical facts, stats, press, or performance history —
only use what I give you, and mark anything uncertain as TBD in
artist-reference.md rather than guessing.

After building, walk me through one real test task end to end (for example,
drafting a festival outreach email) so I can see the delegation working
before I rely on it for anything real.
```

## What happens next

Claude will ask you a handful of questions about yourself as an artist — nothing is invented, if you're not sure of a stat yet, just say so and it gets marked TBD instead of guessed at. Then Claude builds your actual working files, right there in the folder, based on your real answers.

After that, using it day to day is just... talking to Claude in this folder. Ask for a festival outreach email, a press pitch, a bio update, a lyric idea — Claude figures out which agent should handle it and hands it off automatically. Every agent logs what it did before the session ends, so your tracker stays current without you having to remember to update it.

## Want to see it mapped out first?

Download `how-it-works.html` from this repo and open it in your browser (double-click it after downloading — it won't render if you view it directly on GitHub). It's a visual walkthrough of the setup steps above, plus a diagram of how the four agents hand work to each other once everything's running.

## What's in this repo

You generally won't need to open these by hand — the prompt above has Claude build your own versions of them. They're here so you can see what "done" looks like, or fill them in yourself if you'd rather skip the interview:

- `CLAUDE.md.template` — top-level instructions Claude reads first
- `artist-reference.md.template` — the one shared facts file every agent checks before doing anything
- `agents/*.md.template` — the four agent definitions (booking, manager, writer, assistant)
- `how-it-works.html` — the visual walkthrough

---

Made by an artist, for artists. Fork it, rename it, make it yours.
