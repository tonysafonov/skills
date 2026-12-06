# skills

**Agent skills that measure before they claim.** Each one came out of a production app I build and run,
and each ships with the numbers from it.

| Skill | The problem | Command | Proof |
|---|---|---|---|
| [**howmanyusers**](https://github.com/tonysafonov/howmanyusers) | You find out how many users your backend holds when it falls over | `/howmanyusers:howmanyusers` | 1,300 concurrent users on 2 vCPU, bottleneck found and fixed ([case study](https://github.com/tonysafonov/starter-bench)) |
| [**mcp-diet**](https://github.com/tonysafonov/mcp-diet) | An MCP server quietly eats your agent's context | `/mcp-diet:mcp-diet` | Yandex Tracker: 24.8k → 1.2k tokens of tool definitions ([server](https://github.com/tonysafonov/yandex-tracker-mcp-lite)) |
| [**adr**](https://github.com/tonysafonov/adr) | Agents forget why the code is the way it is, and "fix" deliberate decisions | `/adr:adr` | 72 decisions recorded on a production app, shown to agents when they open the code they govern |
| [**goalpost**](https://github.com/tonysafonov/goalpost) | Your agent gets green by editing, skipping or deleting the tests | `/goalpost:goalpost` | Production FastAPI monorepo: test setup 12 → 18/20, one-file runs 18.7 → 10.5 s, a core change the Stop hook used to wave through now blocks ([runs](https://github.com/tonysafonov/goalpost/tree/main/evals/runs)) |
| [**codex-migration**](https://github.com/tonysafonov/claude-codex) | Moving a Claude Code setup to Codex breaks things silently | `/codex-migration:codex-migrate`, then `/codex-migration:codex-parity` | Repeatable parity checks after the move |

## Install

```bash
claude plugin marketplace add tonysafonov/skills
claude plugin install adr@tonysafonov        # or howmanyusers, mcp-diet, goalpost, codex-migration
```

All five at once:

```bash
for s in howmanyusers mcp-diet adr goalpost codex-migration; do claude plugin install "$s@tonysafonov"; done
```

- **Updates:** Claude Code starts third-party marketplaces with auto-update off. Turn it on in
  `/plugin` → Marketplaces → tonysafonov → Enable auto-update, or update one plugin with
  `claude plugin update <skill>@tonysafonov`.
- **Commands are prefixed** with the plugin name (`/plugin:skill`), as in the table. The skills also start on their own when a
  request matches, but the command is the reliable way.
- **Codex, Cursor and others:** copy a repo's `skills/` folder into your agent's skills folder. Each repo
  says which parts are Claude Code only.

## Make them yours

These are starting points. Fork them and edit them. Keep personal settings in your `CLAUDE.md` or
`AGENTS.md`, so updates don't overwrite them. Issues with what went wrong in a real session are the most
useful kind.

## Who I am

Anton Safonov. I build and run a production web and Telegram app solo, with agents writing most of the
code. These skills are what keeps that code honest. More at [tonysafonov.com](https://tonysafonov.com).

## Also by me

- [yandex-tracker-mcp-lite](https://github.com/tonysafonov/yandex-tracker-mcp-lite): lean MCP server for Yandex Tracker, 9 tools, ~1.2k tokens of tool definitions.
- [gramkit](https://github.com/tonysafonov/gramkit): Telegram Mini App + web starter (FastAPI, Vue or Next.js).
- [gramkit-ts](https://github.com/tonysafonov/gramkit-ts): the same in TypeScript (Hono, Drizzle, Node or Bun).

## License

MIT
