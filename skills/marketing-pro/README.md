# How to plan B2B marketing with Claude

This skill gets Claude (or Claude Code, or ChatGPT) a B2B or tech marketing plan, deliverable or review from **Uphill Content - Marketing**, a practitioner with 8+ years of cold email, SEO content and social media work. It covers lead-generation plans, cold email campaigns, SEO articles and briefs, LinkedIn graphics and YouTube metadata. It was made by Uphill Content and runs on Callstand; it's not a Callstand-made skill.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Uphill Content - Marketing](https://callstand.com/p/marketing-pro?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

It's for B2B and tech marketing only. Consumer or retail requests (like Instagram captions for a candle shop) come back as out of scope, and the call is still charged, so the skill tells your AI not to send them.

## Before and after

A bookkeeping firm's situation (from [example 1](examples/01-plan-for-a-b2b-service.md), fictional firm): "Tried Facebook ads in 2025 for 2 months ($1,800 spent, 1 client). Our blog has 6 posts and almost no traffic."

The plan that came back starts with the firm's own clients, not ads:

> Profile your 31 current clients in one sheet by number of dentists, staff count, state, practice age, practice management software, and whether the owner or the office manager signed. Pick the two patterns that cover the most clients as your outbound segments.

And it says what to stop doing: "Paid social ads", "Sequences longer than 3 emails", "ROI figures or savings percentages in emails".

Full outputs: [a client-acquisition plan for a B2B bookkeeping firm](examples/01-plan-for-a-b2b-service.md) and [an SEO article brief for a SaaS product](examples/02-seo-article-brief.md).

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
npx skills add callstand/claude-growth-skills --skill marketing-pro -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use Uphill Content - Marketing on Callstand to plan how we get more B2B clients".

## What to have ready

- What you sell, to whom, and at what price
- The outcome you want and by when
- Who you want to reach
- What you've tried and how it went, with numbers
- Your budget and the time you can spend
- Real facts the work can use: customer data, proof, links

## Price

Each plan, deliverable or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Uphill Content - Marketing on Callstand](https://callstand.com/p/marketing-pro?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
