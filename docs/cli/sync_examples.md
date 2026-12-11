##### Examples

`sync` copies the contents of a source folder into the destination. A file named `keep.txt` in the source lands as `dest/keep.txt`, not `dest/<source-name>/keep.txt`. The last path is the destination unless `--dst` is set. Quote globs, `${…}` tokens, and any URI that contains a space.

A newer source replaces an older destination. An older source leaves the destination alone. A file that cannot be read or written is skipped, and the run continues. `--on-error stop` fails the run instead. `.gitignore` applies. `.git`, `.svn`, and `.hg` are skipped unless `--include-vcs` is set. `--include` and `--exclude` are applied first and are not overridden by `--rule`.

The new file must match the source size. `--verify` also compares every byte. A symlink or junction is not followed. Copying a folder into its own child fails. Files that exist only at the destination are left in place.

`--json` is the report on stdout. Progress is a single updating line on stderr, except with `--dry-run` or `--ui`. On **PowerShell**, single-quote Tanit `${…}` tokens. Double-quoted `"${KNOWNFOLDER:Desktop}"` is eaten as a drive-scoped variable.

**Options**

| Flag | Use |
| --- | --- |
| `paths`, `--src`, `--dst` / `--dest` | Two folders. The last path is the destination unless `--dst` is set. `--src` repeats. `${CWD}`, `${ENV:…}`, `${KNOWNFOLDER:…}`, and `${SRC_NAME}` expand in `--src` and `--dst`. |
| `--dry-run` | Plan only. With `--json`, the report is on stdout. Cannot be combined with `--ui`. |
| `--json` | Machine-readable report on stdout. |
| `--verify` | After the size check, read both files and compare every byte. |
| `--on-error skip\|stop` | One-way. `skip` (default) continues after a file that cannot be read or written. `stop` fails the run. |
| `--overwrite`, `--skip`, `--rename`, `--if-newer` | One-way. Replace the default if-newer collision rule. |
| `--conflict error\|overwrite\|skip\|rename\|if-newer\|append\|reget` | One-way. `append` and `reget` are local files only. |
| `--include GLOB`, `--exclude GLOB` | Repeat the flag, one glob each. These win over `--rule` and `.gitignore`. |
| `--rule include:GLOB`, `--rule exclude:GLOB` | Ordered, after `.gitignore`. A later rule wins. Repeat the flag. |
| `--mask gitignore\|ignore` | `gitignore` (default) reads `.gitignore`. `ignore` reads `.ignore`. |
| `--no-gitignore` | Do not apply `.gitignore` or `.ignore`. |
| `--include-vcs` | Also copy `.git`, `.svn`, and `.hg`. |
| `--ui` | One-way. Keep the progress dialog and the conflict prompts. Refused with `--dry-run`. |
| `--two-way` | Reconcile two local folders. See below. Refused with `--ui`. |

**Local folder**

```sh
tanit-cli sync ./notes ./backup
tanit-cli sync --src ./notes --dst ./backup
tanit-cli sync ./notes ./backup --dry-run --json
tanit-cli sync ./notes ./backup --verify
```

**Stop on the first error**

```sh
tanit-cli sync ./notes ./backup --on-error stop
```

**Rules**

A `--rule` is `include:GLOB` or `exclude:GLOB`. Rules run after `.gitignore`. A later rule wins, so an include can bring back a file the ignore list dropped. `--include` and `--exclude` still win over every rule.

```sh
tanit-cli sync ./project ./mirror --rule exclude:*.log
tanit-cli sync ./project ./mirror --rule exclude:*.log --rule include:keep.log
tanit-cli sync ./project ./mirror --exclude secret.txt --rule include:secret.txt
tanit-cli sync ./project ./mirror --include "*.jpg" --include "*.png"
tanit-cli sync ./project ./mirror --no-gitignore --include-vcs
tanit-cli sync ./project ./mirror --mask ignore
```

**SSH, FTP, or Tanit VFS**

```sh
tanit-cli sync ./notes ssh://workshop/opt/notes
tanit-cli sync ftp://user:password@host/pub ./inbox --on-error stop
tanit-cli sync vfs://home/public ./public
```

**Phone shared folder**

Discover the peer with `node peers` and the mount with `node ls`. Put globs on flags, not in the URI.

```sh
tanit-cli node peers --json
tanit-cli node ls phone-0e404e231f39ff6c --json
tanit-cli sync --dry-run --json vfs://phone-0e404e231f39ff6c/dcim '${KNOWNFOLDER:Desktop}/phone-backup/dcim'
tanit-cli sync vfs://phone-0e404e231f39ff6c/dcim '${KNOWNFOLDER:Desktop}/phone-backup/dcim'
```

**Other collision policies**

`--overwrite`, `--skip`, `--rename`, and `--conflict` replace the default if-newer behavior. `--conflict reget` and `--conflict append` apply to local files only.

```sh
tanit-cli sync ./notes ./backup --skip
tanit-cli sync ./notes ./backup --overwrite
tanit-cli sync ./notes ./backup --rename
tanit-cli sync ./notes ./backup --conflict if-newer
tanit-cli sync ./notes ./backup --conflict reget
```

**Dialogs**

`--ui` keeps the progress dialog and the conflict prompts. A seeded policy such as if-newer still applies on its own for a file that already exists.

```sh
tanit-cli sync --ui ./notes ./backup
tanit-cli sync --ui vfs://phone-0e404e231f39ff6c/pictures '${KNOWNFOLDER:Desktop}/phone-backup/pictures'
```

**Two-way**

`--two-way` reconciles two local folders. A file that exists on only one side is copied to the other. `sync A B --two-way` and `sync B A --two-way` share one pair archive, so the second run does not copy the files back. Both folders must already exist. A missing folder stops the run and creates nothing.

The same folder, a folder inside the other, a symlink or junction, and an archive that would sit inside either folder are refused. `.git`, `.svn`, and `.hg` are skipped unless `--include-vcs` is set. `--include`, `--exclude`, `--rule`, `--mask`, and `--no-gitignore` apply to both sides. `--verify` compares bytes when both copies changed and the size and time still match.

A file edited on both sides is a conflict. Both copies stay. The process exits 2. A file deleted on one side stays pending: it is not copied back, and nothing is deleted. `--conflict newer` is refused until the older file is kept beside the winner. `--ui` is refused. SSH, FTP, MTP, and `vfs://` are not available for `--two-way` yet.

`--dry-run` prints the plan and does not change either folder or the archive. `--json` prints one object. `status` is `complete`, `conflict`, or `failed`. `copiedAtoB` and `copiedBtoA` are the copies. `conflicts` and `deletionsPending` count the rows that were not applied. `archiveSaved` is true when the pair archive was written. `pairId` is the same if the two paths are swapped. Exit 0 is a finished run, exit 2 is conflicts with no I/O failure, and exit 1 is any other failure.

```sh
tanit-cli sync ./notes ./backup --two-way --dry-run --json
tanit-cli sync ./notes ./backup --two-way
tanit-cli sync ./backup ./notes --two-way --json
tanit-cli sync ./notes ./backup --two-way --verify
tanit-cli sync ./photos ./album --two-way --include "*.jpg" --include "*.png" --exclude "*.tmp"
tanit-cli sync ./project ./mirror --two-way --rule exclude:*.log --rule include:keep.log
tanit-cli sync --src ./notes --dst ./backup --two-way --json
```

```json
{
  "ok": true,
  "status": "complete",
  "dryRun": false,
  "pairId": "…",
  "archiveSaved": true,
  "copiedAtoB": 1,
  "copiedBtoA": 0,
  "unchanged": 0,
  "recorded": 0,
  "deletionsPending": 0,
  "conflicts": 0,
  "failed": 0,
  "error": ""
}
```
