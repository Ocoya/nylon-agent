<p align="center">
  <a href="https://www.nylon.dev"><img src="assets/icon.png" alt="Nylon" width="96" /></a>
</p>

<h1 align="center">Nylon agent skill and plugins</h1>

<p align="center">
  Let Claude, Cursor, Gemini CLI, Codex or your own agent publish, schedule and validate posts on every social network, retry what failed, connect accounts and answer the inbox, with one API key, through <a href="https://www.nylon.dev">Nylon</a>.
</p>

<p align="center">
  <a href="https://github.com/Ocoya/nylon-agent"><img src="https://img.shields.io/badge/skill-nylon-111114?style=flat-square" alt="nylon skill" /></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-mcp.nylon.dev-111114?style=flat-square" alt="MCP server" /></a>
  <a href="#licence"><img src="https://img.shields.io/badge/licence-MIT-111114?style=flat-square" alt="MIT" /></a>
</p>

This repository holds the **`nylon` skill** (the rules an agent follows when it uses Nylon: take profile ids from `list_profiles`, read each network's limits, validate when unsure, confirm before anything public, read every network's result, never post twice) and the plugin manifests that bundle it with Nylon's hosted MCP server, `https://mcp.nylon.dev`.

Every option needs a **Nylon API key** (`nylon_live_...`) from the [API page](https://www.app.nylon.dev/api) of the Nylon app. Set it as `NYLON_API_KEY`; the plugins read it from there.

## Install

**Any agent, with the skills CLI** ([skills.sh](https://skills.sh)):

```bash
npx skills add Ocoya/nylon-agent
```

**Claude Code plugin** (skill and MCP server together):

```bash
/plugin marketplace add Ocoya/nylon-agent
/plugin install nylon@nylon
```

**Gemini CLI extension:**

```bash
gemini extensions install https://github.com/Ocoya/nylon-agent
```

**Cursor:** the repository is a Cursor plugin (`.cursor-plugin/`), or add the server alone in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "nylon": { "url": "https://mcp.nylon.dev", "headers": { "Authorization": "Bearer nylon_live_..." } } } }
```

**Just the MCP server:** every client is covered at [docs.nylon.dev/mcp/connect](https://docs.nylon.dev/mcp/connect). For clients that only run local servers there is the stdio server [`@nylon-dev/mcp`](https://www.npmjs.com/package/@nylon-dev/mcp) on npm, and for code, scripts and CI the typed client and CLI [`@nylon-dev/sdk`](https://www.npmjs.com/package/@nylon-dev/sdk).

## Things to ask

> Post "We just shipped dark mode" with this screenshot to our LinkedIn and X, and tell me if any network refused it.

> Schedule our launch video as a reel on Instagram and TikTok and a Short on YouTube for 9am tomorrow, New York time.

> Which posts failed this week? Retry the ones that can be retried.

## What's here

| Path | For |
| --- | --- |
| `skills/nylon/SKILL.md` | The skill itself |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.cursor-plugin/` | Cursor plugin |
| `gemini-extension.json` | Gemini CLI extension |
| `mcp.json` | The remote MCP server, `https://mcp.nylon.dev` |

## Links

- Docs: [MCP server](https://docs.nylon.dev/mcp/get-started), [REST API](https://docs.nylon.dev/api-reference), [SDK and CLI](https://docs.nylon.dev/sdk)
- Privacy: [nylon.dev/legal/privacy](https://www.nylon.dev/legal/privacy)
- Support: [support@nylon.dev](mailto:support@nylon.dev)

<a id="licence"></a>

## Licence

MIT © Nylon
