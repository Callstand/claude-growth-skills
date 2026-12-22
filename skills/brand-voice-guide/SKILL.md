---
name: brand-voice-guide
description: Turns a brand's best real writing into a short brand voice guide (a few clear traits with before/after examples, how tone shifts by channel, a word list, style rules and paste-ready instructions for AI tools), or reviews and fixes a voice guide the user already has, by calling the Callstand Brand Voice Guide skill through the Callstand connector. Use when the user asks for a brand voice guide, tone of voice guide, brand style guide for writing, or instructions so their AI writes in their brand's voice.
---

# Brand Voice Guide (Callstand connector skill)

This skill connects you to the Callstand Brand Voice Guide skill. The work happens on Callstand: your job is to collect the user's real writing samples, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Create a brand voice guide for us" / "Define our tone of voice"
- "Write instructions so ChatGPT or Claude writes like our brand"
- "Review our voice guide" / "Our guide says we're 'bold and authentic' and nobody follows it"

## 2. Collect these facts first

Ask only for what's missing. Real samples matter most: the guide is built from them. Never write samples for the user.

| Ask the user for | Put it in |
|---|---|
| The brand, what it sells, and who the customers are | `business` |
| What the guide is for (e.g. "a guide our team and AI tools follow for Instagram, email and the website") | `goal` |
| 3 to 5 real pieces of writing that sound right (emails, posts, support replies, a talk transcript) | `artifact` |
| Anything that sounds wrong | `artifact` |
| Competitors to sound different from | `artifact` |
| The channels they write for | `artifact` |
| Words they always or never use, and any existing style rules | `artifact` |
| Their current guide (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `SAMPLES THAT SOUND RIGHT: ...`, `SOUNDS WRONG: ...`, `COMPETITORS: ...`, `CHANNELS: ...`, `WORDS: ...`, `OUR CURRENT VOICE GUIDE: ...`.

## 3. Make one call

- **New guide:** call `draft` with `capability: "brand-voice-guide"`.
- **User already has a guide:** call `critique` with `capability: "brand-voice-guide"` and the guide plus their samples in `artifact`.
- **Rewrite a piece of copy in a voice they've already defined:** call `draft` with `capability: "brand-voice-guide"`, the guide and the copy in `artifact`, and `MODE: apply` as its first line.

Send only what the user gave you. Don't invent samples, values or customer quotes.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the paste-ready AI instructions and the "check with the team" list.
2. Point out items marked [TEST], [CHECK] or [decide]: those are the user's decisions.
3. Offer one revision: once the team has tried the guide on real pieces, offer to run `critique` on the updated version (another $0.50).
4. Never invent samples or facts about the brand.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
