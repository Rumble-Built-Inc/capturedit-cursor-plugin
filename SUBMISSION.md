# Cursor Marketplace — submit-ready notes

**Submit at:** https://cursor.com/marketplace/publish  
**Public repo:** https://github.com/Rumble-Built-Inc/capturedit-cursor-plugin  
**Canonical monorepo path:** `packaging/cursor-plugin/`

## Paste into portal

| Field | Value |
|-------|--------|
| Repository URL | `https://github.com/Rumble-Built-Inc/capturedit-cursor-plugin` |
| Plugin name | `capturedit` |
| Publisher | Rumble Built, Inc. |
| Contact | support@gotcaptured.com |
| Short description | Your CapturedIt library in Cursor |
| **Logotype URL** | `https://khjjwpceloakitfrbkka.supabase.co/storage/v1/object/public/branding/logos/capturedit-logotype.png` |
| Homepage | https://gotcaptured.com |
| Support | https://gotcaptured.com/support |
| Privacy | https://gotcaptured.com/privacy |
| Terms | https://gotcaptured.com/terms |

**MCP server URL:** `https://mcp.capturedit.app/api/mcp` (OAuth / DCR — no API keys in the repo)

**Reviewer demo (if asked):**  
Login https://gotcaptured.com/login · `openai-mcp-review@gotcaptured.com` · password from local secrets only · seed titles: Portland store launch, Q1 pricing experiment, Onboarding checklist.

**Positive tests:** list libraries → search “Portland store launch” → ask about Q1 pricing → optional save a text note.

## Pre-submit status

- [x] Public repo created and pushed
- [x] Local symlink: `~/.cursor/plugins/local/capturedit` → monorepo package
- [ ] Human: open Cursor, enable local plugin, complete OAuth smoke
- [ ] Human: submit form while signed into Cursor account

## After listing

Update marketing/Connections copy if Marketplace URL differs; re-run `scripts/sync-cursor-plugin-public.sh` before each re-index.
