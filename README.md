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
| [**howmanyusers**](https://github.com/tonysafonov/howmanyusers) | How many users can your backend handle? Load-tests it, finds the bottleneck, checks the fix. [Case study](https://github.com/tonysafonov/starter-bench) |
| [**codex-migration**](https://github.com/tonysafonov/claude-codex) | Moves your Claude Code setup to Codex and checks that nothing broke. |
| [**mcp-diet**](https://github.com/tonysafonov/mcp-diet) | How much of your agent's context does an MCP server eat? Measures it and cuts it. Case: Yandex Tracker, 24.8k → 1.2k tokens ([yandex-tracker-mcp-lite](https://github.com/tonysafonov/yandex-tracker-mcp-lite)) |
| [**adr**](https://github.com/tonysafonov/adr) | Your agents forget why the code is the way it is. Records each decision from the sessions where it was made, and shows it to any agent that opens the code it governs. |

More are coming as they're good enough to share.

## Also by me

- [yandex-tracker-mcp-lite](https://github.com/tonysafonov/yandex-tracker-mcp-lite): lean MCP server for Yandex Tracker, 9 tools, ~1.2k tokens of tool definitions.
- [gramkit](https://github.com/tonysafonov/gramkit): Telegram Mini App + web starter (FastAPI, Vue or Next.js).
- [gramkit-ts](https://github.com/tonysafonov/gramkit-ts): the same in TypeScript (Hono, Drizzle, Node or Bun).

## License

MIT
