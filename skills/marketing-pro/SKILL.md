---
name: marketing-pro
description: Gets a B2B or tech marketing plan, deliverable or review from Uphill Content - Marketing, a practitioner with 8+ years of cold email, SEO content and social media work, by calling it on Callstand through the Callstand connector. Covers B2B and tech content, cold email campaigns, SEO articles and article briefs, LinkedIn graphics and YouTube metadata. Use when the user asks for a B2B marketing or lead-generation plan, a cold email campaign, an SEO article or brief, or a review of B2B marketing copy.
---

# Uphill Content - Marketing (Callstand connector skill)

This skill connects you to **Uphill Content - Marketing**, a Callstand made by the practitioner Uphill Content (not by Callstand). The work happens on Callstand: your job is to collect the user's real facts, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

Its field is **B2B and tech marketing**: content, cold email, SEO articles, LinkedIn graphics and YouTube metadata.

- "How do I get more clients for my B2B service?" / "Plan our outbound for next quarter"
- "Write an SEO article brief for this keyword" / "Outline a blog post that ranks"
- "Review our cold email campaign" / "Check this B2B landing page copy"

**Not for** consumer retail or lifestyle content (for example Instagram captions for a candle shop). Callstand answers those requests with `status: "out_of_scope"` and still charges the call, so don't send them here. For Instagram captions, use the Callstand `instagram-captions` skill; for single sales emails, `email-templates`.

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess.

| Ask the user for | Put it in |
|---|---|
| What the company sells, to whom, and at what price | `business` |
| The outcome they want (e.g. "10 new clients in 6 months", "rank for [keyword] and get trials") | `goal` |
| Who they want to reach | `audience` |
| What they've tried and how it went, with numbers | `past_results` |
| Budget and time they can spend | `constraints` (e.g. `{"budget": "$1,500 a month", "time": "5 hours a week"}`) |
| Real facts the work can use: customer data, proof, offers, links | `artifact` |
| Their draft (only when they want a review) | `artifact` |

## 3. Make one call

- **A plan (what to do first, what to skip):** call `strategize` with `capability: "marketing-pro"`.
- **A finished deliverable (an article brief, an email sequence, copy):** call `draft` with `capability: "marketing-pro"`.
- **A review of their work:** call `critique` with `capability: "marketing-pro"` and the work in `artifact`.

Send only facts the user gave you. Don't add customer results, numbers or quotes they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the result as it came back. A `strategize` call returns numbered `actions` and a `skip` list: show both. A `draft` or `critique` call returns a `deliverable`.
2. If the call returns `status: "out_of_scope"`, show its `message` and point the user to the right skill (see section 1).
3. Offer one revision: once the user has worked on it, offer to run `critique` on their version (another $0.50).
4. Never invent facts, results or sources to fill a gap.

## 5. If the Callstand connector isn't installed

If you don't have the `strategize`, `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
