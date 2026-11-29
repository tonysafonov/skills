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
| [**howmanyusers**](https://github.com/tonysafonov/howmanyusers) | How many users can your app hold? Load-test, profile and fix a backend the way Arjay McCandless scores servers: a code pre-scan, two rented VPS, realistic users from your analytics, 5-minute holds, CPU prices and profiles, a fix ladder, a chaos test, an honest report. Case studies: a Python framework 220 → 1,400 users on the same 2-vCPU box; Python vs TypeScript on the same night. |
| [**codex-migration**](https://github.com/tonysafonov/claude-codex) | Two skills to migrate workflows from Claude Code to Codex and verify parity for instructions, tools, hooks, permissions, and settings. |

More are coming as they're good enough to share.

## Also by me

- [gramkit](https://github.com/tonysafonov/gramkit): Telegram Mini App + web starter (FastAPI, Vue or Next.js).
- [gramkit-ts](https://github.com/tonysafonov/gramkit-ts): the same in TypeScript (Hono, Drizzle, Node or Bun).

## License

MIT
