---
name: press-release-template
description: Checks that the user has real news, finds the angle, and writes a one-page press release a busy reporter can use plus the pitch email to send it with, or reviews a press release the user already drafted, by calling the Callstand Press Release Writer through the Callstand connector. Never invents numbers, quotes or claims. Use when the user asks to write, fix or check a press release, news release, media release, funding or product launch announcement, or a pitch email to reporters.
---

# Press Release Writer (Callstand connector skill)

This skill connects you to the Callstand Press Release Writer. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a press release for our product launch" / "...for our funding round"
- "Write the pitch email to send this to reporters"
- "Check my press release" / "Will a reporter actually read this?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never write a quote the person didn't say or approve.

| Ask the user for | Put it in |
|---|---|
| The company, what it does, and who it serves | `business` |
| What the release should announce and who should cover it | `goal` |
| The press they want: local, trade, investors, customers | `audience` |
| The announcement: what happened or will happen, when, where | `artifact` |
| Facts and numbers they can stand behind | `artifact` |
| The people involved and their titles | `artifact` |
| Quote material: what the founder or spokesperson actually thinks, and why they did it | `artifact` |
| The media contact (name, email, phone) | `artifact` |
| The release date or embargo | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `THE ANNOUNCEMENT: ...`, `FACTS WE CAN STAND BEHIND: ...`, `PEOPLE: ...`, `QUOTE MATERIAL: ...`, `MEDIA CONTACT: ...`, `RELEASE DATE: ...`, `MY DRAFT: ...`.

## 3. Make one call

- **New release (with its pitch email):** call `draft` with `capability: "press-release-template"`.
- **User already has a draft:** call `critique` with `capability: "press-release-template"` and their draft in `artifact`.

Send only facts the user gave you. Don't add statistics, superlatives ("first", "leading"), partners or quotes they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back: the news check, the release, the pitch email and the "check before you send" list.
2. Point out every [FILL] and [DRAFT QUOTE]: quotes must be approved by the person quoted, and anyone named (investors, retailers, partners) should agree to be named.
3. Offer one revision: if the user edits the release, offer to run `critique` on the new version (another $0.50).
4. Never invent numbers, quotes or claims to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
