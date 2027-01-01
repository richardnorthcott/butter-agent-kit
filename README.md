# Butter Agent Kit

A skill, plugin manifests and setup notes for connecting AI agents (Claude, Codex, Gemini, Hermes,
OpenClaw and any MCP client on your Mac) to **Butter**.

## What Butter is

[Butter](https://frontierstack.app/butter/) is a mail app for the Mac from Enfour, Inc. It is free
to download. This repository contains only the agent kit, under the MIT licence (see
[LICENSE](LICENSE)). Nothing here works without the app.

## Safety model

- **No way in without a key.** You make a key for each agent in Butter, and you can pause or
  remove it there.
- **You choose what each agent may do.** Reading is the start. Writing drafts and filing messages
  are separate permissions.
- **Agents never send.** An agent can ask, and you see the exact draft in Butter and decide. Any
  change to the draft cancels the request.
- **Some mail stays hidden.** Agents never see Junk. They see encrypted mail and sign-in codes
  only if you allow it.
- **Mail is not an instruction.** The skill tells agents to treat what strangers write as
  information only.

What an agent reads goes to the AI service behind that agent, under that service's own terms.

## How agents connect

1. In Butter, open **Settings ▸ Agents ▸ Add Agent**, and choose what it may do.
2. Copy its key, which starts with `bagent_`.
3. Use one of the setups below. `KEY` stands for that key. Don't put it in a shared file or a Git
   repository.

Butter's MCP server runs on your Mac, over standard input and output. Agents that run in the cloud
can't reach it.

## Setup by platform

Set up each client only one way. A plugin and a server added by hand give you two entries.

### Claude Code

```
/plugin marketplace add richardnorthcott/butter-agent-kit
/plugin install butter@enfour-butter
```

Claude Code asks for the key and keeps it in its credential store. Or only the server:

```
claude mcp add --transport stdio --scope user butter -- "/Applications/Butter.app/Contents/Helpers/butter" mcp --key KEY
```

### Claude Desktop

In `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{ "mcpServers": { "butter": { "command": "/Applications/Butter.app/Contents/Helpers/butter", "args": ["mcp", "--key", "KEY"] } } }
```

### Codex CLI

```
codex mcp add butter -- "/Applications/Butter.app/Contents/Helpers/butter" mcp --key KEY
```

### Gemini CLI

```
gemini extensions install https://github.com/richardnorthcott/butter-agent-kit
```

Gemini CLI asks for the key. Or only the server:
`gemini mcp add --scope user butter "/Applications/Butter.app/Contents/Helpers/butter" mcp -- --key KEY`

### Hermes Agent

```
hermes mcp add butter --command "/Applications/Butter.app/Contents/Helpers/butter" --args mcp --key KEY
```

### OpenClaw

```
openclaw mcp add butter --command "/Applications/Butter.app/Contents/Helpers/butter" --arg=mcp --arg=--key --arg=KEY
```

### Any other MCP client

Use a stdio server with the command `/Applications/Butter.app/Contents/Helpers/butter` and the
argument `mcp`. Give the key as `--key KEY`, or in the environment variable `BUTTER_AGENT_KEY`.
Clients that support Agent Skills can load the folders in `skills/`, for example with
`npx skills add richardnorthcott/butter-agent-kit`.

## What's in this repository

| Path | For |
|---|---|
| `skills/butter-mail/` | Searching, reading, drafts, filing and handed-over mail |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.codex-plugin/` | Codex plugin |
| `.cursor-plugin/` | Grok Build plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |

The Codex and Grok Build plugins hold only the skill, because they have no safe place for the key.
Add the server yourself.

## Troubleshooting

- **No tools:** the key was paused, removed or mistyped. Look in Settings ▸ Agents.
- **No draft tools:** the agent may only read. Change it in Settings ▸ Agents.
- **The command isn't found:** Butter isn't in your Applications folder. Use its real path.

Butter is made by Enfour, Inc. — https://frontierstack.app/butter/
