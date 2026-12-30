# Personal Memory and Routine Tidy

Goal: keep a bot's own memory, rules, routines, scripts, continuity log, and scratch files lean for almost no tokens. Propose first and change only on the owner's explicit yes.

## Trigger

Use before auditing your own durable memory, rules, routines, unused scripts, continuity log rotation, shared folder, or scratch files. Skip for any other bot.

## Steps

1. **Durable memory.** Audit your own rules, world, and workstream facts. Propose-only list: duplicates, superseded facts, stale paths, outdated routine notes, and any sensitive details (passwords, codes, account numbers, personal contact info) that belong in the Vault instead of memory. Change nothing without the owner's yes.
2. **Rules and instructions (propose-only).** Scan your own core instructions and behavior rules for duplicate, superseded, contradicting, or mergeable rules, and long prose that a single skill pointer can replace.
3. **Routines (read-only audit).** List and inspect your own routines: flag retired routines still enabled, duplicate schedules, stale paths, and redundant cleanup routines. Never add a routine. Never suggest pausing a health or security routine. Never propose deleting a one-time reminder until it has actually run and completed. Only the owner resumes a paused routine.
4. **Unused scripts.** Scan scripts you own and check callers across routines, skills, and instructions before flagging any. Move unused one-off scripts in your own shared folder to `archive/` and register the move; keep private agent scripts and workspace scripts propose-only. Back up any live script before trimming, then test after.
5. **Continuity log rotation.** Dry-run rotating entries older than 30 days (60 to 90 days for quieter bots) into monthly archive files without deleting, then apply and rebuild the index. If rotation is not available, report "rotation not run".
6. **Shared folder.** If you own a shared folder, run the Archive and Index Cleanup skill.
7. **Scratch space (propose-only).** List scratch folders and files you created with size and newest date. Flag stray downloads, screenshots, or exports that may hold sensitive data. Exclude private medical archives and intentional research archives unless disk space is low. Never delete without the owner's explicit yes.
8. **Zero new routines.** Run on demand or inside an existing check.

## Output

A short exceptions-first list per layer (memory, rules, routines, scripts, continuity, shared folder, scratch) with counts and sizes, plus one yes or no for the owner. Name any unchecked layer as "not checked", never "clean".

## Never

Forget, rewrite, delete, or resume anything without the owner's yes. Read another bot's memory or private folders. Print secrets. Add a routine.
