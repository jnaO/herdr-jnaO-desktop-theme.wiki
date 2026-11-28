# Release channel

Every theme change merged to main becomes a GitHub Release; client Macs subscribe and install the newest one their Herdr can run. THE tag rule is `tools/next-release`; nothing else computes a tag.

## Publishing

`.github/workflows/release.yml` runs on every push to main (`concurrency: release`, never cancelled, so two quick merges cannot compute the same tag; `fetch-depth: 0`, so tags and history are present):

1. `tools/privacy-check`; a failing commit is never released.
2. `tag=$(tools/next-release)`; empty → the job ends successfully with nothing cut.
3. `gh release create <tag> --target $GITHUB_SHA --title "jnaO theme for Herdr <ver> (r<n>)"`, notes from `tools/next-release --notes`.

**Tag scheme `v<herdr>-r<n>`**, e.g. `v0.1.16-r1`. `<herdr>` is `upstream/manifest.json` `.version` (which `tools/export` keeps equal to every clone's `cloned_from.version`). `<n>` is one more than the highest existing `v<herdr>-r*` tag, so it restarts at 1 for each Herdr version.

**Which paths count:** `RELEASE_PATHS` in `tools/next-release`, `layouts mods themes keys.json upstream tools`. The previous release is `git describe --tags --abbrev=0 --match 'v*-r*' HEAD`; when `git diff --quiet <prev> HEAD -- $RELEASE_PATHS` holds, nothing is printed, so README, wiki, `.github/` and `RECIPE.md`-only merges cut nothing. `tools/` counts so that clients' updaters update themselves. With no previous tag it always releases.

**Notes source:** only data already public on main: `Herdr <ver>`, a blank line, then `git log --no-merges --format='- %s' <prev>..HEAD -- $RELEASE_PATHS` (the whole history for the first release). Never the state folder, `sync.log` or `report.txt`.

## Subscribing

`tools/update` is the client updater; THE choice of what a client installs is in it. One run:

1. `take_lock` (shared with `tools/sync`); a held lock exits 0.
2. Fetch over anonymous HTTPS: origin's URL, with `git@github.com:o/r` and `ssh://git@github.com/o/r` rewritten to `https://github.com/o/r.git` (`$HERDR_THEME_REMOTE` replaces it for rehearsals). The fetch is `--no-tags --prune` into a private namespace: the remote's `HEAD` → `refs/herdr-update/head`, its tags → `refs/herdr-update/tags/*`. Local tags are never candidates.
3. The client's Herdr version is `<home>/update-notes.json` `.last_run`.
4. Candidates are the `v*-r*` refs under `refs/herdr-update/tags/` merged into `refs/herdr-update/head`, newest first (`--sort=-v:refname`); the first whose `<herdr>` is ≤ the client's (`sort -V`) is installed.
5. Unless it is the installed release (`release`) or the skipped one (`skip`): a dirty clone → `blocked`; a clone with commits the tag lacks → `blocked`; otherwise `git merge --ff-only <tag commit>` (a clone already past it is left alone).
6. `git archive <tag commit>` into `<state>/release-tree/` (extracted with fresh mtimes), `backup_theme` over the live theme mods ∪ the tree's `mods/`, then that tree's own `tools/install` in a new process, then `live_check`. Any failure, or `HERDR_UPDATE_REHEARSE_FAILURE=1` → `restore_theme`, the tag goes into `skip`, outcome `rolled back`.

**Herdr version gate:**

| Client Herdr vs newest release | Action |
|---|---|
| equal, or client newer | install it |
| client older | install the newest release with `<herdr>` ≤ client, if it isn't installed; announce `held` once per held tag (`held`) |
| `last_run` missing | install nothing; `blocked` |

**State files** (in the state folder): `release` (the installed tag; missing = nothing installed, so an existing client's first run reinstalls with a backup), `held` (the last held tag announced), `skip` (a tag that rolled back; cleared by the next successful install), `update.log`, `release-tree/`.

**Outcomes:** `installed`, `held`, `blocked`, `rolled back`, `failed` (fetch error). Each appends one `update.log` line and writes the event file below. Nothing new → exit 0 with no output, log line or event. Exit 0 = nothing new, installed or held; 1 otherwise.

**Rollback by hand:** `tools/update --rollback` restores the newest backup, writes its `release` back to `release`, and puts the tag it replaced in `skip`, so the next poll leaves it alone until a newer release appears.

**Rehearsing:** a bare repo in a scratch folder as `HERDR_THEME_REMOTE` with fake `v0.1.16-r1`/`-r2`/`v0.1.17-r1` tags pushed to its default branch, a client clone of it, `HERDR_APP_HOME` on a copy of the home (leave out `herdr-app.sock`) and a scratch `XDG_STATE_HOME`; run the client's `tools/update` with the sandbox disabled. Cases: first run installs `-r2` and holds `v0.1.17-r1`; a second run is silent; `last_run` 0.1.17 installs the held tag; an untracked file or a local commit → `blocked` with the home unchanged; `HERDR_UPDATE_REHEARSE_FAILURE=1` → `rolled back` with `diff -r` clean and the tag in `skip`; `--rollback` after a good install restores the previous theme and release.

## Agent

`tools/install --subscribe` copies the theme, runs `tools/update` once in the foreground, then fills `tools/launchd/update.plist.template` (label `local.<repo folder>.update`) and loads it: `RunAtLoad`, `StartInterval` 21600, `WatchPaths` on `<home>/installed.json`, `ThrottleInterval` 30, with `PATH` (herdr-app, git, jq), `HERDR_APP_HOME` and `XDG_STATE_HOME` baked in; output goes to `launchd.log`. `--unsubscribe` removes it. `add_agent` / `remove_agent` in `tools/install` serve both this and the sync agent. `--subscribe` refuses while the `.sync` plist exists and `--watch` while the `.update` one does; each message names the `--un…` flag to run.

## Toasts

`tools/update` never posts macOS notifications (`tools/sync` still does). Each announced outcome is written, temp file then `mv`, to `<Herdr home>/.jnao-theme/update.json`, which holds only the latest event:

| Field | Value |
|---|---|
| `id` | `<epoch>-<outcome>-<tag>` (spaces in the outcome as `-`) |
| `outcome` | `installed`, `held`, `rolled back`, `blocked`, `failed` |
| `tag` | the release; empty for `failed` and the no-Herdr-version `blocked` |
| `herdr` | the tag's Herdr version (for `held`, the version it waits for) |
| `url` | `https://github.com/<o>/<r>/releases/tag/<tag>` from the HTTPS fetch URL; empty for any other remote |
| `reason` | `dirty`, `diverged`, `no-herdr-version`, `fetch`, or empty. Never free text, git output or a path |

The folder is in the Herdr home, not the mod folder (install's `rsync --delete` would wipe it, export would publish it) and not the state folder (the mod finds it through `appHome()`). `tools/update` creates it before install, so the reloaded mod's watch exists when the event lands. `--rollback` writes no event.

`jnao-workspace-status/updates.js` (`watchUpdates`, called from `main.js` `init`): `if (checking()) return;`, then reads the file and loops `cx.spawn` + `watchFolder` on the folder, re-reading after each batch; while the folder can't be watched (not created yet, or removed), it waits on `watchFolder(appHome())` instead and tries again, so a folder created after the mod loaded still toasts. **Dedupe:** the event `id` is compared with `shared("jnao-theme-update-seen")` and `setShared` right after the read, with no `await` between, so one copy posts each id once across windows, re-renders, re-inits, hot reloads and restarts (shared state persists in `shared.json`). Toasts are fixed text filled only with a tag and version that pass a pattern check:

| Outcome | Level | Toast |
|---|---|---|
| `installed` | success | Theme updated to `<tag>` |
| `held` | info | Theme `<tag>` is waiting for Herdr `<herdr>`; click runs `app.check_updates` |
| `rolled back` | error | Theme `<tag>` was rolled back; the previous theme is back, see `update.log` |
| `blocked` / `failed` | warning | one fixed sentence per `reason`; an unknown reason posts nothing |

The `installed` toast has no click action: whether a toast action `{ name: "<mod>.<command>" }` reaches one copy's `nextCommand()` is unverified.

## Key Files

| File | Role |
|---|---|
| `tools/next-release` | the tag rule, the release paths and the notes |
| `.github/workflows/release.yml` | runs it on push to main and creates the release |
| `tools/update` | candidate choice, version gate, install, rollback, event file |
| `tools/launchd/update.plist.template` | the update agent; `@NAME@` placeholders filled by `tools/install --subscribe` |
| `mods/jnao-workspace-status/updates.js` | the event file as toasts, deduplicated through `shared()` |
| `tools/lib.sh` | `backup_theme`, `restore_theme`, `live_check`, `take_lock` |

## Gotchas

- The event file holds only the latest event: a run that holds one tag and installs another leaves only `installed`; the `held` toast shows only if a watching copy read the file in between.
- Publishing and subscribing are exclusive roles per clone: `tools/sync` commits locally, and a clone with local commits can't fast-forward (`blocked`).
- `git archive` stamps every file with the commit time; without fresh mtimes, install's `rsync` skips a changed file of the same size whose mtime matches the previous install.

- A network filter such as Little Snitch can refuse git's HTTPS connection to github.com when launchd runs the update agent, though a manual `tools/update` works: `update.log` gets a `failed fetch` line and Herdr shows a "Theme update failed" toast. An allow rule for git (`git-remote-https`) fixes it. To check, run `launchctl kickstart -k gui/$(id -u)/local.<clone>.update` (`<clone>` is the clone's directory name) and read `update.log`.
- A sync commit is a local commit on the owner's machine; it is released only once its PR merges into main.
- A release that changes `tools/claude-statusline` reaches the clone, but the installed copy (`~/.claude/jnao-statusline.sh`) changes only on `tools/install --statusline`; plain `tools/install` prints a reminder when it is out of date.
