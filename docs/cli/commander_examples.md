##### Examples

Dual-pane VFS browser (Midnight Commander style). Local folders, `vfs://`, `ssh://`, `ftp://`, and phone `vfs://phone-…` mounts. Needs an interactive terminal and host-linked FTXUI (`PM_PLUGIN_FTXUI=OFF`).

```sh
tanit-cli commander
tanit-cli mc
tanit-cli commander --left '${KNOWNFOLDER:Desktop}' --right vfs://phone-0e404e231f39ff6c/dcim
tanit-cli mc ./inbox '${KNOWNFOLDER:Desktop}/phone-photos'
```

Starts on **Places** (same catalog idea as the Win32 file panel: Desktop / Downloads / drives / `vfs://` / phones / bookmarks / SSH). F1 Places. Backspace at a drive root returns to Places. Enter a folder → cursor on the first real entry; leave (`..` / Backspace) → cursor restored on that folder’s entry.

**Columns:** top bar shows **Size** / **Mod time** (both on by default). F9 opens Options (S / M to toggle). Panes are a fixed 50/50 split.

**Viewer (F3):** viewer registry — `.md` uses `html::markdown_to_terminal` (same pretty console pass as `search --md` / skills; structured text, no SGR inside FTXUI; pretty budget 8 MiB then falls back to text). Other text streams with a sparse line-offset index (less / mcview / bigview style): never loads the whole file as one string, hard cap **2 GiB**. Optional `$VIEWER` on local files still wins (argv-only).

**Marks:** Space toggles `*` mark and advances; `!` commands and future multi-ops use marked set when non-empty.

**Commands (`!`):** `commands.json` external entries via `run_selection_async` / `cmd_run::Runner` (OwnRibbon perItem). Footer job strip; Ctrl+K cancels.

**Listings:** folder opens / refresh / post-op reloads run off-thread with a generation tag; title shows `…` while loading.

**Copy / move (F5 / F6):** in-app progress dialog — items done/total, per-file bytes, speed, gauges. Conflicts open a Manual dialog (src/dest + sizes; **Cancel default**; ↑↓ / 1–9 / Enter). Marks (Space) copy as a batch. Esc cancels; `p` pauses.

**Safety:** destructive confirms default to **Cancel**; conflict choices default to Cancel (not Overwrite); F4 remote edit disabled; editor/viewer argv-only; leaf names validated.

**Code:** `src/cli/commander/` (`model`, `vfs`, `edit`, `jobs`, `commands`, `viewer`, `actions`); `pm_image_cmd_commander.cpp` is the FTXUI shell.

**Keys:** F1 Places · F2 rename · F3 view · F4 edit (local) · F5 copy · F6 move · F7 mkdir · F8 delete · F9 columns · `!` commands · `/` glob · Space mark · Tab pane · Enter open · Backspace parent · Ctrl+R refresh · Ctrl+K cancel jobs · F10 quit · Esc then 1–0 for F-keys · Ctrl+C quit.
