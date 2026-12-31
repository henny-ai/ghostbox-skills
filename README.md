# GhostBox for Claude

[GhostBox](https://ghostbox.me) gives every site its own email address that forwards to the inbox
you already use. This plugin lets Claude make a private address when it signs you up for something,
list and label the ones you have, and pause any address that starts getting spam. Claude never sees
your real address and can't delete addresses. Free for 10 addresses.

It holds the GhostBox connector (`https://ghostbox.me/mcp`) and a skill that teaches Claude when to
hand out an address instead of your real one, to reuse one address per site, and to pause instead of
delete. Sign in with your email when you connect.

## Use the skill without the plugin

Agents that read the `SKILL.md` format can take the `ghostbox` folder on its own:

```bash
git clone https://github.com/henny-ai/ghostbox-skills
cp -r ghostbox-skills/ghostbox ~/.claude/skills/ghostbox   # Claude Code
cp -r ghostbox-skills/ghostbox ~/.codex/skills/ghostbox    # OpenAI Codex
```

Then add the connector, `https://ghostbox.me/mcp`, where your app adds a remote MCP server, and sign
in with your email. In Claude Code:

```bash
claude mcp add --transport http ghostbox https://ghostbox.me/mcp   # then /mcp to sign in
```

## Links

- Docs: https://ghostbox.me/agents
- Support: https://ghostbox.me/support
- Privacy: https://ghostbox.me/privacy
- Terms: https://ghostbox.me/terms

## What it runs and sends

This plugin has no scripts, hooks or programs. It adds one skill (instructions for Claude) and one
connector, and Claude's requests go only to GhostBox's server at `https://ghostbox.me/mcp`: the
website and label for a new address, changes to your addresses, and lookups of the ones you have.
The [privacy policy](https://ghostbox.me/privacy) says what GhostBox stores and for how long.

## License

Copyright (c) 2026 Henny Labs LLC. All rights reserved. You may install and use this plugin with
GhostBox; see [LICENSE](LICENSE) for the terms.
