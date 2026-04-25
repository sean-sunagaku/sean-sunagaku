# 👋 Hi, I'm sean-sunagaku

I build AI agent infrastructure — teams of sub-agents that ship OSS, improve products, and operate themselves.

## Featured projects

### 🔍 [promptlint-mcp](https://github.com/sean-sunagaku/promptlint-mcp)
[![npm](https://img.shields.io/npm/v/promptlint-mcp.svg?label=npm)](https://www.npmjs.com/package/promptlint-mcp)
[![downloads](https://img.shields.io/npm/dm/promptlint-mcp.svg)](https://www.npmjs.com/package/promptlint-mcp)
[![stars](https://img.shields.io/github/stars/sean-sunagaku/promptlint-mcp.svg?style=flat)](https://github.com/sean-sunagaku/promptlint-mcp)

Static linter for AI prompts. Catches contradictions, redundancy, ambiguity, long examples, and politeness fluff. CLI + MCP server. Zero network, MIT.

```sh
npm install -g promptlint-mcp
claude mcp add promptlint -- npx -y promptlint-mcp
```

### 🔁 [ai-auto-improve-app](https://github.com/sean-sunagaku/ai-auto-improve-app)
Auto-improvement loop for AI tools. **Customer AI** uses the tool, writes feedback in emotion-words. **Developer AI** reads feedback, patches code. Repeat 5–7 rounds. Each round is a commit. Used end-to-end to ship `promptlint-mcp`.

### 🚀 [ai-launch-team](https://github.com/sean-sunagaku/ai-launch-team)
5-agent OSS launch team. npm publish, GitHub Release, awesome-mcp PRs, Discussions seeds, social drafts, OG/avatar SVG→PNG — all from one `launch.sh` invocation. Pairs with `ai-auto-improve-app`: one builds, one ships.

### 🧩 [claude-code-plugin](https://github.com/sean-sunagaku/claude-code-plugin)
Plugins / skills / agent definitions for Claude Code workflows.

---

**Stack I lean on**: Claude Code · MCP · TypeScript · Node · GitHub Actions

DMs / questions open via [Discussions on any repo](https://github.com/sean-sunagaku/promptlint-mcp/discussions). PRs welcome.
