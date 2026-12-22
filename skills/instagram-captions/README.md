# How to write Instagram captions with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write three captions for one specific post (Reel, carousel, photo, Story or TikTok) in your voice: a first line that works before the "more" cut, search keywords in the caption itself, one call to action and a few specific hashtags, plus alt text. It also reviews a caption you wrote. It never invents results, prices or customer stories.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Instagram Captions](https://callstand.com/skills/instagram-captions?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A coach's caption for a client's Reel (from [example 2](examples/02-review-a-coach-caption.md), fictional people):

> Strong is the new skinny!!! 💪🔥 Look at this QUEEN go!!! So proud of all my ladies crushing it every single day. Age is just a number!!!

After one review through the skill:

> Carol, 52, couldn't lift 45 lb without back pain 10 months ago. Today she deadlifts 135 lb.
>
> If you're over 40 and lifting feels risky for your back, that's exactly where Carol started.

Full outputs: [three captions for a candle launch](examples/01-product-launch-captions.md) and [a review of a fitness coach's caption](examples/02-review-a-coach-caption.md).

## Install

**1. Connect Callstand** (once):

- **Claude:** open [Callstand in Claude's connector directory](https://claude.ai/directory/connectors/callstand) → Connect, then sign in or create your free Callstand account. (Or add it by hand: Settings → Connectors → Add custom connector → paste `https://callstand.com/mcp`.)
- **Claude Code:** run this, then type `/mcp` inside Claude Code and sign in:

  ```bash
  claude mcp add --transport http callstand https://callstand.com/mcp
  ```

- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → choose OAuth → Create, then sign in. In a chat, type `@` and pick Callstand.

**2. Add the skill** (Claude Code). Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add callstand/claude-growth-skills
```

```bash
claude plugin install callstand-growth@callstand-growth-skills
```

Or use the skills CLI instead (Node.js 22.20 or later):

```bash
npx skills add callstand/claude-growth-skills --skill instagram-captions -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Instagram Captions skill to write captions for this post".

## What to have ready

- What the post is and what it shows or says
- Who the account is and its voice
- The audience
- The goal of this post: reach, comments, saves, clicks, sales or DMs
- Facts the caption can use, plus keywords, offer or link
- Your caption, if you want a review instead

## Price

Each set of captions or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Instagram Captions on Callstand](https://callstand.com/skills/instagram-captions?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
