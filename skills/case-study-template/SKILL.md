---
name: case-study-template
description: Turns customer interview notes or a call transcript into a customer case study (result-first headline options, a results box, the customer as the hero, real quotes, a gap list of questions to ask), writes interview questions for a case study, or reviews a case study the user already wrote, by calling the Callstand Case Study Writer through the Callstand connector. Never invents numbers or quotes. Use when the user asks to write, fix or check a customer case study, customer success story, client story or testimonial page, or wants questions for a case study interview.
---

# Case Study Writer (Callstand connector skill)

This skill connects you to the Callstand Case Study Writer. The writing happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a case study from this customer interview" / "Turn this call transcript into a success story"
- "What should I ask our customer for the case study?"
- "Review our case study" / "Is this case study believable?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never write a quote the customer didn't say or approve.

| Ask the user for | Put it in |
|---|---|
| What they sell, and to whom | `business` |
| What the case study should do (win similar customers, support sales calls) | `goal` |
| Who will read it | `audience` |
| Which job: write the case study, write interview questions, or review one | `artifact` (as `MODE:`) |
| Where it will be used: web page, one-page PDF, sales deck | `artifact` |
| The interview notes or transcript: the customer, the problem before, why they chose the product, how the rollout went, results with numbers and dates | `artifact` |
| Quotes the customer approved, word for word | `artifact` |
| Anything that must stay out (revenue, competitor names) | `artifact` |
| Their draft (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `MODE: ...`, `WHERE IT WILL BE USED: ...`, `INTERVIEW NOTES: ...`, `APPROVED QUOTES: ...`, `DON'T USE: ...`, `MY CASE STUDY: ...`.

## 3. Make one call

- **New case study or interview questions:** call `draft` with `capability: "case-study-template"`.
- **User already has a case study:** call `critique` with `capability: "case-study-template"`, the facts and their draft in `artifact`.

Send only facts the user gave you. Don't add numbers, results, quotes or customer details they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back: the angle, headline options, the case study and the list of gaps.
2. Point out every [QUOTE NEEDED], [NUMBER NEEDED] and [NEEDED] slot, and remind the user to get the customer's written approval of the final text before publishing.
3. Offer one revision: once the user fills the gaps or edits the draft, offer to run `critique` on the new version (another $0.50).
4. Never invent numbers, quotes or customer details to fill a slot.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
