# Privacy gate

The repo and this wiki are public. THE check is `tools/privacy-check`; the pre-commit hook and CI only call it.

## What it matches

Fixed strings, case-insensitive, over files that would be published:

- home-folder path forms: the macOS, Linux and Windows user-folder prefixes;
- the value of `$HOME`, the local hostname (`scutil --get LocalHostName`, else `hostname -s`) and `git config user.email` — locally only; in CI (`$CI` set) only the path forms apply.

The path patterns are built from string fragments so the script never matches itself; it also excludes its own path.

It deliberately does **not** match the login name: the login equals the theme's `jnao-*` prefix, so it would fail on legitimate content.

## Scope

| Invocation | Files |
|---|---|
| `tools/privacy-check` | tracked and untracked-but-not-ignored (`git grep --untracked`) |
| `tools/privacy-check --staged` | the index (`git grep --cached`), used by `tools/hooks/pre-commit` |
| `.github/workflows/privacy.yml` | the checkout, on every push and pull request |
| `.github/workflows/release.yml` | the checkout, on every push to main, before a release is cut; release notes are commit subjects, which no invocation scans |

The hook needs `git config core.hooksPath tools/hooks` once per clone.

## Key Files

| File | Role |
|---|---|
| `tools/privacy-check` | the patterns and the scan |
| `tools/hooks/pre-commit` | runs it with `--staged` |
| `.github/workflows/privacy.yml` | runs it in CI |
| `.github/workflows/release.yml` | runs it before every release |
| `.gitignore` | keeps Herdr session state (`layouts/.state/`, `settings.json`, `view.json`, `window.json`, `shared.json`, `seen.json`, `installed.json`, `telemetry/`) and generated files out |

## Gotchas

- The wiki is a separate git repo with no hook; run the same patterns over wiki pages before pushing them.
- Nothing committed may carry an absolute path. Scripts resolve the Herdr home, the repo root and their tools at run time.
