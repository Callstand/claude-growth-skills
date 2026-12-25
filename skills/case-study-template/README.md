# How to write a case study with Claude

This skill gets Claude (or Claude Code, or ChatGPT) to turn your customer interview notes or call transcript into a case study: result-first headline options, a results box, the customer as the hero, your real quotes, and a list of questions to fill any gaps. It can also write the interview questions, or review a case study you already wrote. It never invents numbers or quotes: anything missing comes back as a [QUOTE NEEDED] or [NUMBER NEEDED] slot.

It's a connector skill: the `SKILL.md` tells your AI what to ask you and then calls [Case Study Writer](https://callstand.com/skills/case-study-template?utm_source=github&utm_campaign=claude-growth-skills) through the Callstand connector. The work happens on Callstand.

## Before and after

A software company's case study draft (from [example 2](examples/02-review-a-vague-case-study.md), fictional clinic and company):

> **Maplestone Animal Hospital Partners With Tallyhaven**
>
> The Results: Amazing results. Staff are happier and the practice runs more smoothly than ever. "Tallyhaven has completely transformed our practice!" said the team.

After one review through the skill:

> **How Maplestone Animal Hospital cut overtime from 61 hours to 24 in two quarters**
>
> Scheduling now takes Priya about 1.5 hours a week, roughly 4.5 hours back every week. "I stopped building the schedule on Sunday afternoons," says Priya Shah, practice manager at Maplestone Animal Hospital.

Full outputs: [a case study (web page and one-page PDF) from interview notes](examples/01-case-study-from-interview-notes.md) and [a review of a vague, product-first case study](examples/02-review-a-vague-case-study.md).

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
npx skills add callstand/claude-growth-skills --skill case-study-template -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask "Use the Callstand Case Study Writer to write a case study from these interview notes".

## What to have ready

- What you sell, and who will read the case study
- Your interview notes or call transcript: the problem before, why they chose you, how the rollout went, results with numbers and dates
- Quotes the customer approved, word for word
- Anything that must stay out (revenue, competitor names)
- Where it will be used: web page, PDF, sales deck
- Your draft, if you want a review instead

## Price

Each case study, set of interview questions or review costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up.

## Learn more

[Case Study Writer on Callstand](https://callstand.com/skills/case-study-template?utm_source=github&utm_campaign=claude-growth-skills) · [All growth skills](../../README.md) · [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills)
