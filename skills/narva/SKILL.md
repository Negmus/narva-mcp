---
name: narva
description: Make faceless YouTube videos and Shorts with Narva. Use when the user wants a YouTube video, documentary, explainer, story, listicle or Short made from a topic or a script, wants to edit or re-render one, cut a Short from a long video, or publish/schedule a video to their YouTube channel. Requires the Narva MCP server (narva.app/mcp).
---

# Narva

Narva turns a topic, a script or a voiceover into a finished faceless video: long 16:9 (1-60 minutes) or a 9:16 Short. It writes the script, narrates it, illustrates every scene (AI images in the chosen style, real archive footage, animated maps and charts), adds word-synced captions and music, makes thumbnails, title, description and tags, and can upload to the user's YouTube channel.

## Start here

1. `get_account` once: credits, plan and connected channels. If it returns `how_to_pay`, the account cannot make videos yet: relay that message as it is.
2. `list_options` once per conversation when the user names a style, voice, language, niche or caption look: pass the ids it returns, not free text.
3. `create_video` with a `topic` (Narva writes the script) or a finished `script` (used word for word; lines starting with `#` are chapter titles). It defaults to autopilot and renders by itself.
4. Poll `get_video` until `status` is `completed`: scripts take about a minute, rendering a 10-minute video a few minutes. Every reply has a `next` hint saying what to do.
5. Share `download_url` and `editor_url`, then `publish_to_youtube` if the user asked.

## Costs and confirmation

- A long video costs about 16 credits per finished minute, a Short about 30. The exact number is in `estimated_credits` once the plan is ready.
- When the user wants to review first, pass `autopilot: false`: the video stops at `script_ready` (read with `get_video(include_script=true)`, change with `update_script`, then `plan_video`) and at `plan_ready` with the cost, before `render_video`.
- Confirm the cost before `render_video` and the channel, title and visibility before `publish_to_youtube`, unless the user already said so. Failed renders are refunded automatically.

## Editing

- `edit_video` takes a change in plain words ("make the intro punchier", "use a map in scene 4"); it returns a proposal with a `proposal_id`, and a second call with that id applies it.
- `edit_scene` changes one scene's narration line, image prompt or motion-graphic overlay. Before the first render edits are free; afterwards a new line or image costs 1 credit and `render_video` re-renders for free.
- `create_short_from_video` cuts a 9:16 Short from a completed long video.

## Connecting

YouTube channels are connected in the Narva web app (`list_youtube_channels` gives the link), not over MCP. A 401 means the client must sign in again; headless clients use a personal access token from Settings → API & MCP on narva.app.
