# How to create a brand voice guide with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to turn your best real writing into a short brand voice guide: a few clear traits with before/after examples, how tone shifts by channel, a word list, style rules, and paste-ready instructions so your AI tools write in your voice. It also reviews and fixes a guide you already have. It builds the guide from your samples and never invents them.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Brand Voice Guide](https://callstand.com/skills/brand-voice-guide?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A voice guide (from [example 2](examples/02-review-a-generic-guide.md), fictional company):

> - We are innovative, passionate, customer-centric and authentic.
> - We are bold.
> - Always be positive.

After one review through the skill, rebuilt from the company's own best email ("Your best-selling SKU lost you $4,180 last month"):

> **2. Candid**
> - *Means:* We say bad news first and plainly, then what to do about it. This replaces "always be positive."
> - *This:* "This product lost money." *Not that:* "This product has room for optimization."

Full outputs: [a voice guide built from three real samples](examples/01-guide-from-real-samples.md) and [a review of a generic voice guide](examples/02-review-a-generic-guide.md).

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
npx skills add callstand/claude-growth-skills --skill brand-voice-guide -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Brand Voice Guide skill to build a voice guide from these samples".

## What to have ready

- Your brand, what it sells and who buys it
- 3 to 5 real pieces of writing that sound right (this matters most)
- Anything that sounds wrong
- Competitors you want to sound different from
- The channels you write for
- Words you always or never use, and any existing rules

## Price

Each guide or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Brand Voice Guide on Callstand](https://callstand.com/skills/brand-voice-guide?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
