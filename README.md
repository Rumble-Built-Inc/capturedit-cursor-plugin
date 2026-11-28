# CapturedIt for Cursor

Use your CapturedIt library inside Cursor via remote MCP and OAuth — search captures, pull context, ask with sources, and save new items.

**Publisher:** Rumble Built, Inc.  
**Homepage:** https://gotcaptured.com  
**Support:** https://gotcaptured.com/support  
**Privacy:** https://gotcaptured.com/privacy  
**Terms:** https://gotcaptured.com/terms  

## Install

### Cursor Marketplace (preferred)

1. Open Cursor → Marketplace / Plugins and install **CapturedIt**, or use the listing once published.
2. When prompted, sign in with **your** CapturedIt account and grant library access.
3. Ask Cursor to search your library or `list_libraries`.

Public package repo (marketplace source): https://github.com/Rumble-Built-Inc/capturedit-cursor-plugin

### Manual remote MCP

In Cursor MCP settings, add:

```text
https://mcp.capturedit.app/api/mcp
```

Complete OAuth with your CapturedIt account.

### Local / API key (advanced)

Not the marketplace path. Use Connect Cursor in the CapturedIt dashboard, or merge a stdio `npx @capturedit/mcp-server` entry into `~/.cursor/mcp.json` with a dedicated API key.

## MCP tools

- `list_libraries` — libraries you granted
- `search_capturedit` — search your library
- `get_context` — recent or query-relevant context
- `ask_capturedit` — Just Ask with sources
- `save_item` — save a note or link

## Local dogfood (before submit)

```bash
mkdir -p ~/.cursor/plugins/local
rm -rf ~/.cursor/plugins/local/capturedit
ln -s "$(pwd)" ~/.cursor/plugins/local/capturedit   # run from this plugin root
```

Restart Cursor, enable the local plugin, complete OAuth, then smoke-test search + ask.

## Sync from CapturedIt monorepo

Canonical copy lives in the private CapturedIt monorepo at `packaging/cursor-plugin/`. Publish by copying that folder’s contents to the **root** of this public repo (not nested).

```bash
# From foundit repo root:
rsync -a --delete \
  --exclude '.git' \
  packaging/cursor-plugin/ \
  /path/to/capturedit-cursor-plugin/
```

## License

MIT (packaging shell and docs only). CapturedIt product and hosted MCP remain proprietary.
