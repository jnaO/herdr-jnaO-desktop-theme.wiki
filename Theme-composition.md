# Theme composition

What belongs to the theme, how the tools find it, and the Herdr rules that shape it.

## What the theme is

One layout, `layouts/jnaO.json`. Everything else is found by following references from it, so there is no list of mods or colour themes to keep in sync:

- **Mods:** `theme_mods` in `tools/lib.sh` starts from every `"mod": "…"` and `"terminal_menu": "…"` in the layout, then follows `mod: "…"` references inside each mod's `.js` (this is how `jnao-new-menu`, opened only from `jnao-tabs`, is found). A referenced mod counts only if its `mod.json` has `cloned_from`; references to Herdr's shipped mods (e.g. `mods/workspace-chrome/plus.svg` assets) are left alone.
- **Colour themes:** `theme_colors` in `tools/lib.sh` reads the layout's root `theme` (a name or `{light, dark}`) and drops Herdr's built-in presets (`HERDR_PRESETS`). The layout names `jnaO-light` (light) and `jnaO` (dark). Herdr's Settings offers a theme named like a layout only under that layout, so it lists `jnaO` only under jnaO but lists `jnaO-light` under every layout.
- **`keys.json`** ships as a reference copy.

`THEME_LAYOUT` in `tools/lib.sh` is THE one place the theme's name lives.

## Moving files between the Herdr home and the repo

The Herdr home (`$HERDR_APP_HOME`, else `~/.config/herdr-app`) is where the theme is edited, because Herdr hot-reloads it there. The repo is the published copy.

| Direction | Tool | Rules |
|---|---|---|
| home → repo | `tools/export` | mirror: deletes repo files missing in the home; refuses when any clone's `cloned_from.version` differs from `upstream/manifest.json`; validates colour themes before writing anything |
| repo → home | `tools/install` | replaces the layout, its mods and every colour theme the layout names; never overwrites `keys.json`, and skips any other colour theme already in the home |
| shipped → `upstream/` | `tools/snapshot-upstream [--from <home>]` | refuses when a clone was cloned from another version than `update-notes.json` `last_run` |

All three skip Herdr's generated `*.d.ts` and `jsconfig.json` (`RSYNC_EXCLUDES`).

## Herdr rules the design depends on

- **No override mechanism.** Shipped mods and layouts are replaced whole on every Herdr start; the only way to change one is `mod.clone` / `layout.clone`, and clones never update. Mod corners are literal `.rounded(n)` calls with no theme token, so restyling them needs a clone. Only layout and settings fields (theme, colours, fonts, pane `radius`) cascade.
- **A mod cannot import from another mod's folder** ("resolves outside the application directory"). `machine.js` therefore exists as two identical copies, in `jnao-spaces/` and `jnao-agents/`; change both.
- **Mods are flat in the home.** The folder name is the mod name, so `mods/jnao-*` cannot be grouped under one folder there. The repo mirrors the home layout, which is also Herdr's share format (`layouts/`, `mods/`, `RECIPE.md`, `preview.png`, topic `herdr-layout`); tooling stays outside `layouts/` and `mods/` so share-format installers copy only the theme.
- **What `mod.clone` rewrites:** the clone's own asset paths `mods/<src>/` → `mods/<clone>/` and self-opening overlay names `mod: "<src>"`. Cross-mod references stay. The sync repeats exactly this rename (see [[Sync engine|Sync-engine]]).
- **Clicks beat the layout file.** Theme picks, sizes and similar live in `layouts/.state/`, which is per machine and never published; a value meant to ship (like the colour theme) must be written into the layout file itself.
- **Herdr opens some UI itself** — confirm, prompt, settings, palette, worktree dialogs and the Settings screen (`frame/`, rewritten every start). Their rounded frames cannot be changed from config.

## Licence headers

Every `.js` file in a clone that has an upstream counterpart starts with `// Modified from Herdr's "<src>" mod (Apache-2.0); see NOTICE.` `machine.js` and `jnao-workspace-status/updates.js` are original and have none; the sync's merge table keeps them as the clone's own files. The header is in the live home too, so merges carry it.

## Key Files

| File | Role |
|---|---|
| `tools/lib.sh` | `HERDR_HOME`, `REPO_ROOT`, `THEME_LAYOUT`, `theme_mods`, `theme_colors`, `cloned_from`, `mod_refs` |
| `tools/export`, `tools/install`, `tools/snapshot-upstream` | the three copy directions above |
| `layouts/jnaO.json` | the theme root: mod refs, `theme`, `terminal_menu`, pane `radius` |
| `upstream/manifest.json` | Herdr version and shipped-file hashes the clones were built from |

## Gotchas

- The tools are bash 3.2 scripts; the interactive shell on macOS is zsh, where `BASH_SOURCE` is empty — run them, don't source `lib.sh` into zsh.
- `herdr-app check` and anything talking to the running app need the Claude Code sandbox disabled.
