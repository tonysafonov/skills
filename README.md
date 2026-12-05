# skills

Agent skills I use on real apps, each in its own repo, all installable from this catalog.

## Install

```bash
claude plugin marketplace add tonysafonov/skills
claude plugin install <skill>@tonysafonov
```

Or one skill in one step (Claude Code 2.1.275+): `claude plugin install <skill> --marketplace tonysafonov/skills`.
Every skill repo also explains how to use it with other agents.

## Skills

| Skill | What it does |
|---|---|
| [**howmanyusers**](https://github.com/tonysafonov/howmanyusers) | Find how many users your backend can sustain with Arjay McCandless’s load-testing method. Run a code pre-scan or simulate real user journeys, confirm capacity with a five-minute hold, and profile bottlenecks. [Starter Bench case study](https://github.com/tonysafonov/starter-bench). |
| [**codex-migration**](https://github.com/tonysafonov/claude-codex) | Two skills to migrate workflows from Claude Code to Codex and verify parity for instructions, tools, hooks, permissions, and settings. |
| [**mcp-diet**](https://github.com/tonysafonov/mcp-diet) | How much of your agent's context does your MCP server eat? Measures tool definitions as the model sees them, the answers tools return and what they cost in your real transcripts. Slims both with patterns that have numbers behind them, then checks with real Claude Code runs that the slimmer server still works. Case studies: Yandex Tracker, 71 tools / ~24.8k tokens → 9 tools / ~1.2k with answers up to 30× shorter, published as [yandex-tracker-mcp-lite](https://github.com/tonysafonov/yandex-tracker-mcp-lite); chrome-devtools-mcp slimmed through config alone. |

More are coming as they're good enough to share.

## Also by me

- [yandex-tracker-mcp-lite](https://github.com/tonysafonov/yandex-tracker-mcp-lite): lean MCP server for Yandex Tracker, 9 tools, ~1.2k tokens of tool definitions.
- [gramkit](https://github.com/tonysafonov/gramkit): Telegram Mini App + web starter (FastAPI, Vue or Next.js).
- [gramkit-ts](https://github.com/tonysafonov/gramkit-ts): the same in TypeScript (Hono, Drizzle, Node or Bun).

## License

MIT
