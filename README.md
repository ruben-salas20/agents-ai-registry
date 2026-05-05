# agents-ai-registry

Official agent registry for the [agents-ai](https://github.com/ruben-salas20/agents-ai) CLI — the npm for AI coding agents.

## What is this?

This repository is the primary registry that `npx agents-ai` queries when you run commands like:

```bash
npx agents-ai list
npx agents-ai add engineering/frontend-dev
npx agents-ai search "react"
```

## Adding your agent

Want to contribute an agent? Here's how:

1. **Fork** this repository
2. **Create** your agent in the correct category folder: `agents/{category}/{agent-name}.md`
3. **Register** it in `registry.json` under the `agents` array
4. **Open a Pull Request** with a clear description of what your agent does

## Agent file format

Each agent is a Markdown file with YAML frontmatter:

```markdown
---
name: My Agent
description: What this agent does and when to use it
category: engineering
author: your-github-username
version: 1.0.0
emoji: 🤖
---

Your agent's instructions and personality go here.
```

## Registry entry format

Add your agent to `registry.json`:

```json
{
  "name": "my-agent",
  "category": "engineering",
  "description": "Brief description of the agent's purpose",
  "path": "agents/engineering/my-agent",
  "tags": ["tag1", "tag2"],
  "author": "your-github-username",
  "version": "1.0.0"
}
```

**Important:** The `path` must match the actual file location exactly (without `.md` extension) and must be relative to the repo root.

## Categories

| Category | Use for |
|----------|---------|
| `engineering` | Development, debugging, architecture, testing agents |
| `marketing` | Content, SEO, social media, growth agents |
| `research` | Technical analysis, benchmarking, evaluation agents |

## License

MIT — same as the CLI.
