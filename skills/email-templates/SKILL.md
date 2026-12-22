---
name: email-templates
description: Writes short sales and follow-up emails that get replies (cold emails, follow-ups after no reply, after a meeting or a proposal, breakup emails, intro and meeting requests) or a full follow-up sequence, from the user's real offer and recipient, or reviews an email they wrote, by calling the Callstand Email Templates skill through the Callstand connector. Use when the user asks to write, fix or check a cold email, sales email, follow-up email or email sequence.
---

# Email Templates (Callstand connector skill)

This skill connects you to the Callstand Email Templates skill. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a cold email to [role] at [company]"
- "They went quiet after my proposal. What do I send?" / "Write a follow-up sequence"
- "Write a breakup email" / "Ask for an intro" / "Request a meeting"
- "Check my cold email" / "Why is nobody replying to this?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| What their company does and for whom | `business` |
| What the email should achieve (e.g. "Get a reply from a prospect who went quiet after our quote") | `goal` |
| The email type: cold, follow-up after no reply, after a meeting, after a proposal, breakup, intro request, meeting request, check-in, thank-you | `artifact` |
| The recipient: name, role, company, what they know about them | `artifact` |
| What happened before: last email, meeting notes, proposal date and amount | `artifact` |
| Real proof: named customers, numbers, case studies they're allowed to use | `artifact` |
| The ask: a call, a yes/no, a reply | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `EMAIL TYPE: ...`, `RECIPIENT: ...`, `WHAT HAPPENED BEFORE: ...`, `PROOF: ...`, `THE ASK: ...`, `MY DRAFT: ...`.

## 3. Make one call

- **New email or sequence:** call `draft` with `capability: "email-templates"`.
- **User already has an email:** call `critique` with `capability: "email-templates"` and their draft in `artifact`.

Send only facts the user gave you. Don't add customers, numbers, deadlines or claims they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the send schedule and the "fill in before sending" list.
2. Point out bracketed slots and merge fields: the user fills them with real facts or deletes them.
3. Offer one revision: if the user edits the email, offer to run `critique` on the new version (another $0.50).
4. Never invent proof or personal details to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
