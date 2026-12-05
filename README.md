# skills

**Agent skills that measure before they claim.** Each one came out of a production app I build and run,
and each ships with the numbers from it.

| Skill | The problem | Say | Proof |
|---|---|---|---|
| [**howmanyusers**](https://github.com/tonysafonov/howmanyusers) | You find out how many users your backend holds when it falls over | "how many users can this server hold?" | 1,300 concurrent users on 2 vCPU, bottleneck found and fixed ([case study](https://github.com/tonysafonov/starter-bench)) |
| [**mcp-diet**](https://github.com/tonysafonov/mcp-diet) | An MCP server quietly eats your agent's context | "my MCP eats tokens" | Yandex Tracker: 24.8k → 1.2k tokens of tool definitions ([server](https://github.com/tonysafonov/yandex-tracker-mcp-lite)) |
| [**adr**](https://github.com/tonysafonov/adr) | Agents forget why the code is the way it is, and "fix" deliberate decisions | `/adr:adr` or "record this decision" | 72 decisions recorded on a production app, shown to agents when they open the code they govern |
| [**codex-migration**](https://github.com/tonysafonov/claude-codex) | Moving a Claude Code setup to Codex breaks things silently | "migrate this repo to Codex" | Repeatable parity checks after the move |

## Install

```bash
claude plugin marketplace add tonysafonov/skills
claude plugin install adr@tonysafonov        # or howmanyusers, mcp-diet, codex-migration
```

All four at once:

```bash
for s in howmanyusers mcp-diet adr codex-migration; do claude plugin install "$s@tonysafonov"; done
```

- **Updates:** Claude Code starts third-party marketplaces with auto-update off. Turn it on in
  `/plugin` → Marketplaces → tonysafonov → Enable auto-update, or update one plugin with
  `claude plugin update <skill>@tonysafonov`.
- **Commands are prefixed** with the plugin name, for example `/adr:adr`. Asking in plain words works too.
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
