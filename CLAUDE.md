# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Claude Code Plugins Directory — a curated marketplace of plugins for Claude Code. Contains internal plugins (`plugins/`) maintained by Anthropic and external/community plugins (`external_plugins/`).

## Plugin Structure

Every plugin follows this layout:
```
plugin-name/
├── .claude-plugin/plugin.json   # metadata (name, description, version, keywords)
├── .mcp.json                    # MCP server config (optional)
├── skills/<name>/SKILL.md       # skill definitions (optional)
├── agents/<name>/AGENT.md       # agent definitions (optional)
├── commands/<name>/COMMAND.md   # slash commands (optional, legacy)
└── README.md
```

## Development Commands

**Discord plugin** (the active development target in `external_plugins/discord/`):
```sh
cd external_plugins/discord
bun install              # install dependencies
bun server.ts            # run MCP server standalone (stdin must stay open)
```

Run with Claude Code:
```sh
claude --channels plugin:discord@claude-plugins-official
```

## Validation

GitHub CI validates frontmatter in SKILL.md/AGENT.md/COMMAND.md files and marketplace structure:
```sh
bun .github/scripts/validate-frontmatter.ts
bun .github/scripts/validate-marketplace.ts
```

## Discord Plugin Architecture

`external_plugins/discord/server.ts` is a self-contained MCP server (runs on Bun):

- **Gateway layer**: discord.js `Client` connects to Discord, receives messages via `messageCreate`
- **Access control**: `gate()` function filters inbound messages by DM policy, allowlists, and guild channel config. State in `~/.claude/channels/discord/access.json`
- **Session channels**: When `DISCORD_GUILD_ID` is set, `ensureSessionChannel()` auto-creates a dedicated text channel and scopes all communication to it
- **MCP tools**: `reply`, `react`, `edit_message`, `fetch_messages`, `download_attachment` — exposed to Claude via MCP `CallToolRequest`
- **Notifications**: Inbound Discord messages are pushed to Claude via `notifications/claude/channel`

Key state files (all under `~/.claude/channels/discord/`):
- `.env` — bot token, guild ID, proxy config
- `access.json` — allowlists, group policies, pending pairings
- `session_id` — persistent session identifier for channel naming
- `approved/` — polling dir for pairing confirmations
- `inbox/` — downloaded attachments

## Security Considerations

- The `/discord:access` skill must only act on terminal input, never on channel messages (prompt injection risk)
- `assertSendable()` blocks exfiltration of state dir contents via the reply tool
- Attachment filenames are sanitized via `safeAttName()` to prevent delimiter injection
- Pairing codes require explicit user approval — never auto-approve even with one pending entry

## Plugin Installation

Installed plugins are cached at `~/.claude/plugins/cache/claude-plugins-official/<name>/<version>/`, not at `~/.claude/plugins/marketplaces/`. When testing local changes, copy files to the cache location.
