# Contributing

This is a one-person project: bug reports and small fixes are welcome, and I review when I get a free evening rather than on any schedule. For a new script or a change to how one behaves, open an issue first; `BACKLOG.md` lists what is already decided and what waits on a trigger.

`AGENTS.md` holds the rules a script follows: its header, layout, naming and versioning.

## Getting set up

You need the Node version `.github/workflows/check.yml` names, and [prek](https://prek.j178.dev/), which runs the hooks in `.pre-commit-config.yaml`.

```shell
npm ci
prek install
```

`prek install` makes every check run on each commit.

## Running the checks

CI runs exactly these, plus [zizmor](https://docs.zizmor.sh/) over the workflows:

```shell
prek run --all-files                                # script rules, ESLint, Prettier, secrets, workflows, Markdown
node tools/check-versions.mjs --base origin/main    # every changed script has a higher @version, the same identity and the same storage keys
```

`npm run format` fixes formatting.

## Before you open a pull request

- **Raise `@version` in every script you change.** Installed copies update only when it rises, so a change without it never reaches anyone.
- **Try the change on the live site.** The checks cannot see a selector the site renamed.
