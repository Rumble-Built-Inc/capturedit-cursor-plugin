---
name: get-started
description: Connect CapturedIt and run a first library search in Cursor.
---

Help the user finish CapturedIt setup after installing the plugin from the Cursor Marketplace (or after adding the remote MCP URL).

1. Confirm the CapturedIt MCP connection is signed in with **their own** CapturedIt account via OAuth. Installing the plugin does not share another user's library. If tools fail with auth errors, ask them to reconnect CapturedIt MCP and complete OAuth again.
2. Prefer Personal library access first. If they use Collaborations, ask them to grant those libraries on the CapturedIt consent screen (Connections → Integrations can edit grants later).
3. Call `list_libraries` once so you know which libraries are available.
4. Run a short `search_capturedit` on a topic they care about, or `ask_capturedit` with one clear question. Cite or reference returned items; do not invent library content.
5. Explain they can save new notes or links back with `save_item` when they ask to keep something.

Do not pitch plans, trials, upgrades, or checkout links. If a tool says access is unavailable for their account, explain the limitation briefly and point them to https://gotcaptured.com/support or https://gotcaptured.com/learn/connecting-cursor-to-your-library.
