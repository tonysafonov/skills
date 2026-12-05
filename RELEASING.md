# Releasing a skill

Each plugin lives in its own repo. This catalog pins every plugin to a release tag (`"ref"` in
`.claude-plugin/marketplace.json`), so users only ever get tagged versions. `main` in a skill repo can hold
unreleased work.

To release a skill:

1. In the skill repo: bump `version` in `.claude-plugin/plugin.json`, add a `CHANGELOG.md` entry, commit.
   Claude Code decides whether installed users get an update by this `version`, not by commits.
2. Tag and push: `git tag vX.Y.Z && git push origin main vX.Y.Z`, then `gh release create vX.Y.Z`.
3. Here: change that plugin's `"ref"` to `vX.Y.Z`, run `claude plugin validate .`, commit and push.
4. Check a fresh install in a throwaway config:

   ```bash
   export CLAUDE_CONFIG_DIR=$(mktemp -d)
   claude plugin marketplace add tonysafonov/skills
   claude plugin install <plugin>@tonysafonov && claude plugin list
   ```

README-only changes in a skill repo need no release: GitHub shows them right away.

A new plugin: add an entry with `"source": {"source": "url", "url": "https://github.com/tonysafonov/<repo>.git",
"ref": "vX.Y.Z"}`, plus a row in the README table.
