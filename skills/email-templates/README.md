# How to write sales and follow-up emails with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write short sales emails that get replies (cold emails, follow-ups after no reply or after a proposal, breakup emails, intro and meeting requests) or a full follow-up sequence with send dates, from your real offer and recipient. It also reviews an email you wrote. It never invents customers, numbers or personal details: anything it can't back up comes back as a bracketed slot.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Email Templates](https://callstand.com/skills/email-templates?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A cold email (from [example 2](examples/02-review-a-cold-email.md), fictional companies):

> My name is Jake and I'm with Crewledger, the leading AI-powered expense management platform revolutionizing how companies handle spend. Our cutting-edge solution leverages machine learning to streamline workflows, boost efficiency and drive ROI across your organization.

After one review through the skill:

> For a contractor your size, month-end often means chasing crews for receipts and coding each expense to the right job by hand.
>
> Crewledger automates that: receipts from field crews get coded to the right job automatically. Halverson Builders cut month-end expense coding from 4 days to 1 after switching.

Full outputs: [a follow-up sequence for a quote that went quiet](examples/01-follow-up-after-a-quote.md) and [a review of a buzzword-heavy cold email](examples/02-review-a-cold-email.md).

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
npx skills add callstand/claude-growth-skills --skill email-templates -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Email Templates skill to write a follow-up to this prospect".

## What to have ready

- The email type (cold, follow-up, after a proposal, breakup, intro or meeting request)
- Who it goes to and what you know about them
- What happened before: last email, meeting, proposal date and amount
- Real proof you're allowed to use: named customers, numbers
- The one thing you're asking for
- Your draft, if you want a review instead

## Price

Each email, sequence or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Email Templates on Callstand](https://callstand.com/skills/email-templates?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
