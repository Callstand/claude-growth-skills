---
name: instagram-captions
description: Writes three Instagram captions for one specific post (Reel, carousel, photo, Story or TikTok) in the account's voice, with a first line that works before the "more" cut, search keywords in the caption, one call to action and a few specific hashtags, or reviews captions the user wrote, by calling the Callstand Instagram Captions skill through the Callstand connector. Use when the user asks for Instagram captions, Reel captions, TikTok captions, caption ideas for a post, or a review of a caption.
---

# Instagram Captions (Callstand connector skill)

This skill connects you to the Callstand Instagram Captions skill. The writing happens on Callstand: your job is to collect the facts about the post, make one call, and show the result. Each call costs $0.50 from the user's Callstand credits.

## 1. When to use it

- "Write a caption for this Reel" / "Give me caption ideas for this photo"
- "Write a TikTok caption for this video"
- "Fix my caption" / "Why does nobody comment or click on my posts?"

## 2. Collect these facts first

Ask only for what's missing. Never fill a gap with a guess, and never invent a result, a price or a customer story.

| Ask the user for | Put it in |
|---|---|
| Who the account is: business or creator, niche, what they sell | `business` |
| The goal of this post: reach, comments, saves, shares, clicks, sales or DMs | `goal` |
| What the post is (Reel, carousel, photo, Story, TikTok) and what it shows or says | `artifact` |
| The account's voice | `artifact` |
| The audience | `artifact` |
| Facts the caption can use: product details, prices, results, dates | `artifact` |
| Keywords, offer, link or brand rules | `artifact` |
| Their caption (only when they want a review) | `artifact` |

Put everything that goes into `artifact` in one block with clear labels, for example `POST: ...`, `ACCOUNT VOICE: ...`, `AUDIENCE: ...`, `FACTS: ...`, `KEYWORDS: ...`, `LINK: ...`, `MY CAPTION: ...`. If a real person appears in the post, make sure the user has their permission to share it.

## 3. Make one call

- **New captions:** call `draft` with `capability: "instagram-captions"`.
- **User already has a caption:** call `critique` with `capability: "instagram-captions"` and their caption in `artifact`.

Send only facts the user gave you. Don't add results, prices, scarcity or claims they didn't state.

If the call returns `status: "needs_input"`, ask the user for the fields listed in `needs` and call again (that response is free).

## 4. Use the result

1. Show the `deliverable` as it came back, including the pick, the first-line character counts and the alt text.
2. Remind the user to adjust the alt text to match the actual photo or video.
3. Offer one revision: if the user edits a caption, offer to run `critique` on the new version (another $0.50).
4. Never invent facts to make a caption stronger.

## 5. If the Callstand connector isn't installed

If you don't have the `draft` and `critique` tools from Callstand, tell the user in one short step and stop:

- **Claude:** open https://claude.ai/directory/connectors/callstand (Callstand in Claude's connector directory) → Connect and sign in.
- **Claude Code:** run `claude mcp add --transport http callstand https://callstand.com/mcp`, then type `/mcp` and sign in.
- **ChatGPT:** Plugins → **+** → Add custom MCP server → `https://callstand.com/mcp` → OAuth → sign in.

New accounts get free credits on sign-up.

## 6. If credits run out

A call that fails with `"Insufficient credits."` includes a `top_up_url`. Give the user that link so they can add credits, then retry when they say they're done.
