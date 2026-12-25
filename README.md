# Claude Growth Skills

Claude skills (agent skills in the `SKILL.md` format) for marketing and growth: B2B marketing plans, sales and follow-up emails, brand voice guides, newsletters, press releases, Instagram captions, customer case studies and llms.txt files. They work in Claude Code as a plugin, and in Claude and ChatGPT through the Callstand connector.

These are **connector skills**: each `SKILL.md` tells your AI what to ask you and which Callstand call to make, and the expert work runs on [Callstand](https://callstand.com/?utm_source=github&utm_campaign=claude-growth-skills), paid per use. The skill files here are MIT-licensed.

## Skills

| Skill | What it does | Runs on | Page |
|---|---|---|---|
| [marketing-pro](skills/marketing-pro/) | Plans B2B and tech marketing (outbound, cold email, SEO content) and writes or reviews the work. Made by the practitioner Uphill Content. | Callstand ($0.50 per run) | [Uphill Content - Marketing](https://callstand.com/p/marketing-pro?utm_source=github&utm_campaign=claude-growth-skills) |
| [email-templates](skills/email-templates/) | Writes short sales and follow-up emails that get replies, or a full follow-up sequence, or reviews the email you wrote. | Callstand ($0.50 per run) | [Email Templates](https://callstand.com/skills/email-templates?utm_source=github&utm_campaign=claude-growth-skills) |
| [brand-voice-guide](skills/brand-voice-guide/) | Turns your best real writing into a short voice guide with traits, a tone map, a word list and instructions for your AI tools, or fixes the guide you have. | Callstand ($0.50 per run) | [Brand Voice Guide](https://callstand.com/skills/brand-voice-guide?utm_source=github&utm_campaign=claude-growth-skills) |
| [newsletter-template](skills/newsletter-template/) | Writes your next newsletter issue from your real updates, plans a format and ideas, or reviews an issue you wrote. | Callstand ($0.50 per run) | [Newsletter Writer](https://callstand.com/skills/newsletter-template?utm_source=github&utm_campaign=claude-growth-skills) |
| [press-release-template](skills/press-release-template/) | Checks you have real news, finds the angle, and writes a one-page release plus the pitch email, or reviews the release you wrote. | Callstand ($0.50 per run) | [Press Release Writer](https://callstand.com/skills/press-release-template?utm_source=github&utm_campaign=claude-growth-skills) |
| [instagram-captions](skills/instagram-captions/) | Writes three captions for one post in your voice, with a first line that works before the "more" cut, one call to action and a few specific hashtags, or reviews yours. | Callstand ($0.50 per run) | [Instagram Captions](https://callstand.com/skills/instagram-captions?utm_source=github&utm_campaign=claude-growth-skills) |
| [case-study-template](skills/case-study-template/) | Turns customer interview notes or a call transcript into a case study with result-first headlines, a results box and real quotes, writes the interview questions, or reviews your case study. | Callstand ($0.50 per run) | [Case Study Writer](https://callstand.com/skills/case-study-template?utm_source=github&utm_campaign=claude-growth-skills) |
| [llms-txt-generator](skills/llms-txt-generator/) | Writes or fixes your site's llms.txt in the current format: the pages an AI agent needs, one factual line per link, only your real URLs. | Callstand ($0.50 per run) | [llms.txt Generator](https://callstand.com/skills/llms-txt-generator?utm_source=github&utm_campaign=claude-growth-skills) |

Each folder has a `SKILL.md`, a README with a before/after example, and `examples/` with real outputs (fictional people and companies).

## Install

**1. Connect Callstand** (once):

- **Claude:** open [Callstand in Claude's connector directory](https://claude.ai/directory/connectors/callstand) → Connect, then sign in or create your free Callstand account. (Or add it by hand: Settings → Connectors → Add custom connector → paste `https://callstand.com/mcp`.)
- **Claude Code:** run this, then type `/mcp` inside Claude Code and sign in:

  ```bash
  claude mcp add --transport http callstand https://callstand.com/mcp
  ```

- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → choose OAuth → Create, then sign in. In a chat, type `@` and pick Callstand.

**2. Add the skills to Claude Code.** Add the marketplace, then install the plugin:

```bash
claude plugin marketplace add callstand/claude-growth-skills
```

```bash
claude plugin install callstand-growth@callstand-growth-skills
```

Or use the skills CLI instead (Node.js 22.20 or later):

```bash
npx skills add callstand/claude-growth-skills -a claude-code
```

In Claude or ChatGPT you can skip step 2: once Callstand is connected, ask for the skill by name, for example "Use the Callstand Email Templates skill to write a follow-up to this prospect".

## Price

Each run costs $0.50 from prepaid Callstand credits; new accounts get free credits on sign-up. If you run out, the error includes a link to add credits.

## More skills

- [Claude Career Skills](https://github.com/callstand/claude-career-skills): résumé checks, cover letters, salary negotiation, LinkedIn headlines and more.
- [Claude YouTube Skills](https://github.com/callstand/claude-youtube-skills): video ideas, titles and thumbnails, scripts, faceless video edit plans and free short-video hooks.
- [Best Claude Skills (Curated)](https://github.com/callstand/best-claude-skills): a curated list of open-source and Callstand skills for marketing, career, YouTube, business, design, writing and more.

## License

The files in this repo are MIT-licensed (see [LICENSE](LICENSE)). The Callstand skills they call are proprietary and run on Callstand.
