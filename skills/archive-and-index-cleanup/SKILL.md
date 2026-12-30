# Archive and Index Cleanup

Goal: keep a bot's own shared folder lean for almost no tokens. Move to archive, never delete.

## Trigger

Use before archiving old working files, moving stray backups, clearing rebuildable caches, or tidying the index of your own shared folder, never another bot's.

## Steps

1. **Dry run first.** Inspect your own folder read-only and list what is stale, unindexed, or broken before moving anything. Maintain a small manifest listing protected paths, private folders (never scanned or printed), and your index file.
2. **Stale files and stray backups.** Flag working files untouched for 14 days or more and `.bak` files outside your archive folder. Skip protected paths and live memory/state files. Move approved items to `archive/`, never delete, never overwrite (add a timestamp suffix on clash), and register each move in your index file in the same step.
3. **Rebuildable caches.** Clear only rebuildable cache files (`__pycache__`, `*.pyc`, `*.tmp`) inside your own folder, never inside private folders, continuity logs, or archive folders.
4. **Broken paths.** Scan Markdown files for broken local paths and fix only your own files. If you move a folder, leave a one-line breadcrumb pointing to the new path. Never edit another bot's file; notify its owner bot instead.
5. **Zero new routines.** Run on demand or inside a check that already runs. Do not add a new schedule or monitor.
6. **Verify.** Back up your index file before updating it, register every move, and re-run the dry run until there are 0 unindexed files and 0 broken paths.

## Output

Short exceptions-first report: what moved (old path, new path), what cache was cleared, and what needs the owner's yes. Name any step that did not run as "not checked", never "clean".

## Never

Delete a note, draft, or log. Touch a protected path, another bot's folder, or any private archive.
