# How to write a newsletter with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to write your next newsletter issue from your real updates (subject line, preview text, one main story and one call to action), or to plan a newsletter's format and issue ideas, or to review an issue you wrote. It never invents links, dates or stories: anything missing comes back as a bracketed slot.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Newsletter Writer](https://callstand.com/skills/newsletter-template?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A weekly issue (from [example 2](examples/02-review-a-list-style-issue.md), fictional newsletter):

> Subject: Stackwise #87
>
> Hope you all had a great week! Lots going on this week so let's dive in.
>
> 1. I published a new guide on raising your rates. Check it out here: [link]

After one review through the skill:

> **Subject:** I went from $75 to $120/hour. 7 of 9 clients stayed.
> **Preview text:** The exact emails I sent them are in my new guide.
>
> Eighteen months ago I was charging $75 an hour. Today I charge $120.

Full outputs: [a monthly issue for a community garden](examples/01-community-garden-issue.md) and [a review of a list-style issue](examples/02-review-a-list-style-issue.md).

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
npx skills add callstand/claude-growth-skills --skill newsletter-template -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Newsletter Writer to write this issue from my notes".

## What to have ready

- What the newsletter is for, who reads it, and how many subscribers
- This issue's material: updates, links, dates, numbers
- The one action you want readers to take
- Your format, if you have one
- Your voice and who signs it
- Your draft, if you want a review instead

## Price

Each issue, plan or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Newsletter Writer on Callstand](https://callstand.com/skills/newsletter-template?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
