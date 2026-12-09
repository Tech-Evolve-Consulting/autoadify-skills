# Autoadify agent skills

Agent skills for [Autoadify](https://autoadify.com): plan, write, schedule and publish
social media posts (Instagram, Facebook, TikTok, LinkedIn, X, YouTube, Threads,
Bluesky) through Autoadify's hosted MCP server, including posts about products from
your connected store and AI images and videos.

| Skill | What it does |
|---|---|
| [`autoadify`](skills/autoadify/SKILL.md) | Connects your agent to `https://mcp.autoadify.com/mcp` (OAuth sign-in) and covers how to post safely: channels first, drafts or a clear yes before publishing, credit costs before generating. |

## Install

**skills.sh** (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add Tech-Evolve-Consulting/autoadify-skills
```

**OpenClaw** (ClawHub)

```bash
openclaw skills install autoadify
```

**Hermes Agent**

```bash
hermes skills tap add Tech-Evolve-Consulting/autoadify-skills
hermes skills install Tech-Evolve-Consulting/autoadify-skills/autoadify
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/Tech-Evolve-Consulting/autoadify-skills
```

The extension connects the MCP server for you; Gemini opens Autoadify sign-in the first time a tool runs.

**Antigravity**

This repo is also an Antigravity plugin (`.antigravity-plugin/plugin.json` + `mcp_config.json`).

For OpenClaw and Hermes, then connect the MCP server (the skill walks you through it):

```bash
# OpenClaw
openclaw mcp set autoadify '{"url":"https://mcp.autoadify.com/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login autoadify

# Hermes
hermes mcp add autoadify --url https://mcp.autoadify.com/mcp --auth oauth
hermes mcp login autoadify
```

Requires an Autoadify Pro, Team or Enterprise plan. Docs:
https://docs.autoadify.com/mcp/overview · Support: support@autoadify.com

## License

The skill files are [MIT-0](LICENSE). Use of the Autoadify service is governed by the
[Autoadify terms](https://autoadify.com/terms).
