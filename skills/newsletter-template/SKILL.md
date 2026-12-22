---
name: newsletter-template
description: Writes the next newsletter issue from the user's real updates (subject line, preview text, one main story and one call to action), plans a newsletter's promise, format and issue ideas, or reviews an issue they wrote, by calling the Callstand Newsletter Writer through the Callstand connector. Use when the user asks to write, plan, fix or check an email newsletter, a newsletter issue, a newsletter template or a newsletter format.
---

# Newsletter Writer (Callstand connector skill)

This skill connects you to the Callstand Newsletter Writer. The writing happens on Callstand: your job is to collect the user's real material, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write this month's newsletter from these notes"
- "Help me plan a newsletter: what format, what to write about"
- "Check my newsletter before I send it" / "Nobody clicks anything in my newsletter"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| What the newsletter is for, who reads it, and how many subscribers | `business` |
| What this issue should do, and the one action they want (reply, click, buy, register) | `goal` |
| The format, if they have one, or "help me pick" | `artifact` |
| This issue's raw material: updates, links, notes, dates, numbers | `artifact` |
| Their voice and who signs it | `artifact` |
| Frequency and any length limit | `artifact` |
| Their draft issue (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `FORMAT: ...`, `THIS ISSUE'S MATERIAL: ...`, `VOICE: ...`, `LENGTH: ...`, `MY ISSUE: ...`. To plan a newsletter instead of writing an issue, put `MODE: plan` as the first line.

## 3. Make one call

- **Write an issue, or plan a newsletter:** call `draft` with `capability: "newsletter-template"`.
- **User already has an issue:** call `critique` with `capability: "newsletter-template"` and their draft in `artifact`.

Send only facts the user gave you. Don't add dates, numbers, links or stories they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the subject line options, the preview text and the "fill in before sending" list.
2. Point out the bracketed slots (links, locations, dates): the user fills them or deletes them.
3. Offer one revision: if the user edits the issue, offer to run `critique` on the new version (another $0.50).
4. Never invent links, dates or facts to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
