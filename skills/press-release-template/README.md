# How to write a press release with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to check that you have real news, find the angle, and write a one-page press release a busy reporter can use, plus the pitch email to send it with. It also reviews a release you already wrote. It never invents numbers, quotes or superlatives: quotes come back marked for the speaker to approve, and anything missing is a [FILL] slot.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Press Release Writer](https://callstand.com/skills/press-release-template?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A startup's funding release (from [example 2](examples/02-review-a-funding-release.md), fictional company):

> **Fieldnote Labs Revolutionizes Youth Sports With Groundbreaking Funding Announcement**
>
> Fieldnote Labs, the world's leading innovative platform for youth sports, is thrilled to announce an exciting new chapter in its journey. The company has secured significant funding...

After one review through the skill:

> **Madison Startup Fieldnote Labs Raises $3.2 Million to Grow Youth Sports Scheduling App**
>
> *Driftwood Ventures leads seed round as leagues using the app more than triple to 1,900; company plans eight Madison hires in 2027*

Full outputs: [a product launch release and pitch email](examples/01-product-launch-release.md) and [a review of a funding release full of hype](examples/02-review-a-funding-release.md).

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
npx skills add callstand/claude-growth-skills --skill press-release-template -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Press Release Writer to write a press release for our launch".

## What to have ready

- What you're announcing, when and where
- The company, what it does and who it serves
- Facts and numbers you can stand behind
- Who's involved, their titles, and what they actually think (for the quote)
- The media contact and the release date
- Your draft, if you want a review instead

## Price

Each release (with its pitch email) or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Press Release Writer on Callstand](https://callstand.com/skills/press-release-template?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
