# components-stats

This file is the source of truth for AI assistant guidance in this repository. `CLAUDE.md` is a symlink to this file so that Claude Code, Codex, Copilot, and other agents share the same rules.

CLI and library that clones every repo in a GitHub org that uses a given npm package, then runs react-scanner over them to count component and prop usage. It is published to npm as `@jimdo/components-stats` by `release.yml` on push to `main` or `beta`. A `beta` push only publishes a version whose string contains `beta`.

## Run it

```sh
npm ci
cp config.example config.json   # set org, pkgName and ghAuthToken (a personal access token with the repo scope); daysUntilStale and components are optional
npm start                       # clean, build, then node build/run.js reads ./config.json from the repo root
```

Node 24.15.0 and npm 12.1.0 come from `volta` in package.json. CI installs that npm on purpose: `allowScripts` is only enforced by npm 12. Clones use `git@github.com:` URLs, so you need SSH access to the org. A run writes `repositories/`, `pkgAdoption.json`, `reports_by_repo-<pkg>/` and `reports_by_repo-<pkg>-raw/` into the current directory. All of them are gitignored. A real org takes a long time.

## Test it

```sh
npm test               # vitest run --coverage over test/**/*.spec.ts
npm run typecheck      # tsc --noEmit
npm run check          # biome (linter and formatter) check --write ./src/, rewrites files
```

There is one spec, `test/buildScannerConfig.spec.ts`. It checks the react-scanner config for a root install with and without a `components` filter, and for a subdirectory install without one.

On a PR, `pr.yml` runs the `build` job: `npm ci`, `npm run build`, `npm test` and a Codecov upload. It does not run biome or `typecheck`. To merge on `main` you need the `build` check and one approving review (branch protection and the repo ruleset) and signed commits (repo and org rulesets). Locally, the husky pre-commit hook runs lint-staged (biome on staged `.ts`) and `vitest run`, and `prepare-commit-msg` opens commitizen.

## Where to be careful

- `typescript` sits in `dependencies`, pinned to the exact version react-scanner 1.2.0 depends on (5.6.2 today). Both are in `bundleDependencies` so they dedupe into one bundled copy. Any bump, even a patch, splits them into two copies and doubles the tarball. `dependabot.yml` ignores `typescript` for this reason. Move it only when react-scanner moves, and to the version react-scanner pins.
- Merging to `main` is the release. `release.yml` runs `repo-scripts/npm-release.ts`, which publishes whenever the `package.json` version is not on the registry yet. The script is called `semantic-release`, but nothing derives the version from commits. Bump it by hand with `npm version`; its `postversion` hook pushes the `v<version>` tag. The dist-tag comes from the version suffix and the branch name. `main` publishes `latest`.
- `config.json` holds a GitHub token. It is gitignored. Do not log it or copy it into a fixture.
- A failed clone or pull is logged and skipped, so a repo can silently drop out of the report. `reports_by_repo-<pkg>/` is wiped before each run. The `-raw` directory is not, so it keeps files from earlier runs.
- The package is ESM (`"type": "module"`). Relative imports need the `.js` suffix at runtime. `./types` gets away without it only because it is imported for types alone.
- The `overrides` block (picomatch, glob, minimatch) exists for open advisories. Removing it brings them back.
- Do not commit, push or open PRs unless asked.

## Before you merge a bump

- `typescript`: never on its own. If react-scanner moved, read its `typescript` pin in `package-lock.json` under `node_modules/react-scanner` and set `dependencies.typescript` to exactly that. Then check that `npm ls typescript` shows one copy and no `node_modules/react-scanner/node_modules/typescript`.
- `react-scanner`, `package-adoption` (pinned exact), `shelljs`: run `npm start` with a real `config.json` against a small org and compare a report file with the previous run. Then `npm pack --dry-run` and look at the tarball size and file list.
- `vitest`, `@vitest/coverage-v8`, `@biomejs/biome`, `lint-staged`, `husky`, `tsx`, `type-fest`, `@types/node`, commitizen: `npm ci && npm test && npm run typecheck && npm run check`. A biome bump can change what `organizeImports` wants. Commit what `npm run check` rewrites. Expect a small unrelated diff: the tree is not clean under the installed biome, and `biome.json` lags that version.
- GitHub Actions (monthly, SHA pinned): check that the version comment next to the new SHA matches the tag.
- Node or npm in `volta` (`engines` only pins node): keep `volta.npm` on 12.x, or `allowScripts` stops being enforced.

Could not run a check? Say so under "Needs a human" in the PR instead of claiming it.
