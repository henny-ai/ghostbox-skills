# GhostBox skills

[GhostBox](https://ghostbox.me) gives each site its own email address that forwards to your real inbox.
The `ghostbox` skill teaches any AI agent to hand out an address instead of your real address, reuse
one address per site, and pause instead of delete.

## Install the skill

```bash
git clone https://github.com/henny-ai/ghostbox-skills
cp -r ghostbox-skills/ghostbox ~/.claude/skills/ghostbox   # Claude Code
cp -r ghostbox-skills/ghostbox ~/.codex/skills/ghostbox    # OpenAI Codex
```

Other agents that read the `SKILL.md` format take the same folder in their own skills directory.
In the Claude app, upload the `ghostbox` folder as a skill. An agent with no skill support (Cursor
rules, an `AGENTS.md`, a system prompt) can take the body of `ghostbox/SKILL.md` as instructions.

## Claude plugin

This repository is also GhostBox's Claude plugin: `.claude-plugin/plugin.json` lists the skill, the
GhostBox connector (`.mcp.json`, `https://ghostbox.me/mcp`) and the icon the Claude directory shows.
In Claude, add GhostBox from the directory and sign in with your email when you connect.

## Connect the MCP server

The skill works best with GhostBox's MCP tools. Clients that sign in with OAuth (claude.ai,
ChatGPT, Claude Code) take only the URL, `https://ghostbox.me/mcp`:

Claude Code: `claude mcp add --transport http ghostbox https://ghostbox.me/mcp`, then `/mcp` to sign in.

Clients without OAuth use an API key from https://ghostbox.me/account or the GhostBox app
(Settings, Agents, Connect an agent). Keep it in the `DECOY_API_KEY` environment variable and send
it as a header:

- Endpoint: `https://api.decoy.henny.ai/mcp` (Streamable HTTP)
- Header: `Authorization: Bearer <your API key>`

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "ghostbox": {
  "url": "https://api.decoy.henny.ai/mcp",
  "headers": { "Authorization": "Bearer ${env:DECOY_API_KEY}" } } } }
```

Other clients take the same URL and header; check how yours reads an environment variable in its
config.

The REST API and its OpenAPI document (`https://api.decoy.henny.ai/v1/openapi.json`) work from any
agent that can run `curl`.

## Accounts and the CLI

Make a GhostBox account at https://ghostbox.me/account (email code, no app needed) or in the
GhostBox iPhone app. The same page adds the forwarding inbox and makes the API key (every plan, Free included) an
agent uses. There is no sign-up through the API. The `ghostbox` CLI is not on npm yet (the npm package named `decoy` is an unrelated
project, so don't install it); use the MCP server or the REST API instead.
