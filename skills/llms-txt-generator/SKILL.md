---
name: llms-txt-generator
description: Writes or fixes a website's llms.txt file in the current llmstxt.org format (the pages an AI agent needs, one factual line per link, only the user's real URLs, nothing that reads like manipulation, and an honest note on what the file can and can't do), by calling the Callstand llms.txt Generator through the Callstand connector. Use when the user asks to create, write, generate, check or fix an llms.txt file, or asks how to help AI assistants and agents find the right pages on their site.
---

# llms.txt Generator (Callstand connector skill)

This skill connects you to the Callstand llms.txt Generator. The work happens on Callstand: your job is to collect the user's real site facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write an llms.txt for my site" / "Create llms.txt for our docs"
- "Check my llms.txt" / "Is this llms.txt right?"
- "How do I help ChatGPT or Claude find the right pages on my site?" (when the user wants the file)

## 2. Collect these facts first

Ask only for what's missing. Never make up a URL, a page or a price.

| Ask the user for | Put it in |
|---|---|
| The site URL and what it is, in one line | `business` |
| What they want the file to do | `goal` |
| Which job: write a new file or check theirs | `artifact` (as `MODE:`) |
| Their key pages: URLs and titles (nav links or sitemap) | `artifact` |
| Their current llms.txt (only when they want a check) | `artifact` |
| Notes: markdown versions of pages, prices that change, who uses the site | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `MODE: ...`, `SITE: ...`, `KEY PAGES: ...`, `NOTES: ...`, `MY LLMS.TXT: ...`.

## 3. Make one call

- **New llms.txt:** call `draft` with `capability: "llms-txt-generator"`.
- **User already has one:** call `critique` with `capability: "llms-txt-generator"` and their file in `artifact`.

Send only URLs and facts the user gave you. Don't add pages you think the site probably has.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back: the honest note on what llms.txt does, the file, why each page is in or out, and how to ship it.
2. Point out any [CHECK] marks and the "pages to add if they exist" list: add those only if the pages are real.
3. Offer one revision: if the user edits the file, offer to run `critique` on the new version (another $0.50).
4. Never invent URLs, pages or prices.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
