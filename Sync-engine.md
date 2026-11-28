# Sync engine

`tools/sync` re-merges the theme onto a new Herdr release and, without `--dry-run`, applies it. THE merge logic is `merge_file` / `merge_tree` in `tools/sync`; nothing else merges.

## Trigger condition

The launchd agent from `tools/install --watch` (refused while the client update agent from `--subscribe` is installed; see Release channel) (`tools/launchd/sync.plist.template`) runs `tools/sync` on any write to `<home>/installed.json` (`WatchPaths`, `ThrottleInterval` 30, no `RunAtLoad`). launchd gives the job a bare PATH, so install bakes the folders of `herdr-app`, `git` and `jq` into the plist, with `HERDR_APP_HOME` and `XDG_STATE_HOME`; moving the repo or those tools means re-running `--watch`.

The run compares the current `installed.json` hashes of exactly the keys in `upstream/manifest.json` `.hashes` (the clone sources plus `layout:<src>`) with the manifest. Equal → exit 0 with no output, log line or notification. `installed.json` is rewritten on every Herdr start, so this comparison, not the file's mtime, decides whether anything happened.

Before comparing it waits (up to 60 s) until `installed.json` and the shipped `mods/` have not changed for 5 s, and takes a `mkdir` lock in the state folder; a second concurrent run exits 0.

## Merge, per clone

1. Copy base (`upstream/mods/<src>`) and theirs (`<theirs home>/mods/<src>`) into staging.
2. **Rename pass** on both: `mods/<src>/` → `mods/<clone>/`, `mod: "<src>"` → `mod: "<clone>"` — the same rename `mod.clone` made.
3. **Radius pass** (`tools/radius`) on both, so a line that differs only by corner size never conflicts.
4. Per file, three sides, any may be missing:

| Base | Ours | Theirs | Result |
|---|---|---|---|
| any | missing | present, base missing | added upstream |
| any | missing | — | stays deleted (the clone deleted it) |
| missing | present | missing | the clone's own file, kept (`machine.js`) |
| present | = base | missing | removed upstream, dropped |
| present | ≠ base | missing | **conflict**, clone's copy kept |
| — | — | = base, or = ours | ours, original bytes |
| — | = base | ≠ base | theirs, original bytes |
| — | ≠ | ≠ | `git merge-file`; non-zero → **conflict** |

5. `tools/radius` again on the result, then `cloned_from.version` set to the new `last_run` (jq without `-S`, preserving key order).

JSON is compared and merged with sorted keys (`normalise`, `jq -S`), because Herdr reorders keys when it clones; only real merges come out key-sorted, unchanged sides keep their original bytes.

The layout merges the same way: base `upstream/layouts/<src>.json`, ours `layouts/jnaO.json`, theirs the new shipped layout, with every `"mod": "<src>"` in base and theirs mapped to its clone (`map_mods`).

Every staged mod then goes through `herdr-app check`, which accepts a folder anywhere. New upstream `openOverlay({ mod: "menu" | "new-menu" … })` lines (absent from base) are reported as warnings; they are not rerouted to `jnao-menu`.

## Apply

Only when there are no conflicts, no failed checks and the repo tree is clean. The backup, restore, live check, lock and notification are the `tools/lib.sh` helpers `backup_theme`, `restore_theme`, `live_check`, `take_lock` and `notify`, shared with `tools/update`:

1. Back up the live clones, the layout and the colour themes the home's or the repo's layout names to `backups/<timestamp>/`, with `mods.txt` (the mods backed up), `themes.txt` (those themes) and `release` (the installed release tag, empty on the owner's machine); last five kept.
2. Per mod: copy the live `*.d.ts` / `jsconfig.json` into the staged folder, move the live folder to `staging/replaced/`, move the staged folder in.
3. `herdr-app check` every live mod and read `herdr-app status` `.errors` (skipped when no window answers). Any failure → restore the backup byte for byte (every mod in `mods.txt` and every theme in `themes.txt` is removed, then the backed-up ones copied back), outcome `rolled back`.
4. `tools/snapshot-upstream --from <theirs>`, `tools/export`, `git commit -m "Sync theme onto Herdr <version>"`. **Never pushes.**

Outcomes (`applied`, `conflict`, `check failed`, `rolled back`, `blocked`) each append one line to `sync.log` and post an `osascript` notification. Exit 0 = nothing changed or applied (dry run: clean); 1 otherwise.

## State folder

`${XDG_STATE_HOME:-~/.local/state}/herdr-jnaO-desktop-theme/`: `staging/` (with `report.txt`, rebuilt each run), `backups/`, `sync.log`, `lock` (shared with `tools/update`, so the two never run at once).

## Rehearsing

`--theirs <folder>` reads shipped sources, `installed.json` and `update-notes.json` from a fake home; point `HERDR_APP_HOME` at a copy of the live home and run the copy of the repo's tools so nothing real changes. `HERDR_SYNC_REHEARSE_FAILURE=1` fails the post-swap check to exercise the rollback. A fake update needs a changed hash in `installed.json` and a new `last_run`.

## Key Files

| File | Role |
|---|---|
| `tools/sync` | trigger check, staging merge, apply |
| `tools/lib.sh` | `take_lock`, `notify`, `backup_theme`, `restore_theme`, `live_check` |
| `tools/launchd/sync.plist.template` | the launchd agent; `@NAME@` placeholders filled by `tools/install --watch` |
| `tools/radius` | the 2px corner rule; skip patterns at its top |
| `tools/snapshot-upstream` | advances `upstream/` after an apply |
| `upstream/` | the merge base; must match the version the clones record |

## Gotchas

- Without the rename pass every renamed line is a spurious conflict, and new upstream lines keep `mods/<src>/` paths that point at the wrong folder.
- `jq -S` on the layout turns a 186-line text difference into the three real edits; dropping it makes every layout merge conflict.
- If `upstream/` is lost or advanced without the clones, merges compare against the wrong base. The shipped sources exist only in the live Herdr home, not in the app bundle, so the base cannot be rebuilt after Herdr has updated.
- BSD sed has no `0,/re/` address; edits that must hit only the first match use perl.
