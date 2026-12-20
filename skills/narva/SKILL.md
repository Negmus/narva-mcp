---
name: narva
description: Make faceless YouTube videos and Shorts with Narva. Use when the user wants a YouTube video, documentary, explainer, story, listicle or Short made from a topic or a script, wants to edit or re-render one, or cut a Short from a long video. Requires the Narva MCP server (narva.app/mcp).
---

# Narva

Narva turns a topic, a script or a voiceover into a finished faceless video: long 16:9 (1-60 minutes) or a 9:16 Short. It writes the script, narrates it, illustrates every scene (AI images in the chosen style, real archive footage, animated maps and charts), adds word-synced captions and music, makes thumbnails, title, description and tags. The MCP server has no access to YouTube: the user downloads the MP4 or publishes it to YouTube from the Narva web app.

## Start here

1. `get_account` once: credits and plan. If it returns `how_to_pay`, the account cannot make videos yet: relay that message as it is.
2. `list_options` once per conversation when the user names a style, voice, language, niche or caption look: pass the ids it returns, not free text.
3. `create_video` with a `topic` (Narva writes the script) or a finished `script` (used word for word; lines starting with `#` are chapter titles). It defaults to autopilot and renders by itself.
4. Poll `get_video` until `status` is `completed`: scripts take about a minute, rendering a 10-minute video a few minutes. Every reply has a `next` hint saying what to do.
5. Share `download_url` and `editor_url`. To post it on YouTube, the user opens `editor_url` and publishes from Narva.

## Costs and confirmation

- A long video costs about 16 credits per finished minute, a Short about 30. The exact number is in `estimated_credits` once the plan is ready.
- When the user wants to review first, pass `autopilot: false`: the video stops at `script_ready` (read with `get_video(include_script=true)`, change with `update_script`, then `plan_video`) and at `plan_ready` with the cost, before `render_video`.
- Confirm the cost before `render_video`, unless the user already said so. Failed renders are refunded automatically.

## Editing

- `edit_video` takes a change in plain words ("make the intro punchier", "use a map in scene 4"); it returns a proposal with a `proposal_id`, and a second call with that id applies it.
- `edit_scene` changes one scene's narration line, image prompt or motion-graphic overlay. Before the first render edits are free; afterwards a new line or image costs 1 credit and `render_video` re-renders for free.
- `create_short_from_video` cuts a 9:16 Short from a completed long video.

## Connecting

A 401 means the client must sign in again; headless clients use a personal access token from Settings → API & MCP on narva.app.
