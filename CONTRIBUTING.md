# Contributing

Thanks for helping improve Git Viewer.

## Local setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

For manual testing, copy `main.js`, `manifest.json`, and `styles.css` into `.obsidian/plugins/git-viewer/` in a Git-backed test vault, reload Obsidian, and open the Git Viewer view.

## Pull requests

- Keep Git Viewer minimal and status-focused.
- Keep History read-only and local-only.
- Keep commit behavior explicit and selected-file only.
- Do not add stage, unstage, push, pull, reset, discard, branch, merge, rebase, or clone behavior.
- Do not add network APIs in plugin code unless the security model and README are updated.
- Do not add clipboard access without explicit user action and documentation.
- Run `./scripts/check.sh` before opening a PR.

## Release assets

Community releases must include:

- `main.js`
- `manifest.json`
- `styles.css`
