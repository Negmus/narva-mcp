---
name: narva-setup
description: Connect the Narva MCP server. Use when the narva plugin was just installed, when Narva tools return 401, or when the user asks how to sign in to Narva.
---

# Connecting Narva

The plugin points at `https://narva.app/mcp`. Nothing to install: the server is hosted.

1. On first use the client opens a Narva consent screen in the browser (OAuth 2.1). Sign in or create an account, approve, done.
2. If the client runs on a server or in a container where the OAuth callback cannot reach it, create a personal access token under **Settings → API & MCP** on narva.app and send it as `Authorization: Bearer <token>` instead.
3. Making videos needs a plan and credits. When a tool says so, relay its message to the user as it is: it says what to do, and the connection does not need to be set up again afterwards.
