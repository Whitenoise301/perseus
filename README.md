# Perseus (v13)

A read-only Chief of Staff and efficiency monitor for your bot team. Perseus measures instruction bloat, idle routines, and messy handoffs, helps you set up a shared reference library and open-domain book libraries for your bots, and changes nothing without your yes.

**One-click import in Grok Bot:** [Add Perseus](https://x.ai/bot/HxHFTW15salVLYZ2KdCXt)

Maintained by `@whitenoise301` under the MIT License.

## What it does

- Measures waste first, then brings you a short ranked list of exceptions in the format "Checks met, except these items."
- Reports catalog cost (always-loaded text, paid every turn) and body load (on-demand skills and files, paid only when opened) as separate numbers.
- Proposes trims, skill splits, and "Before you..." pointers. The bot that owns the work applies any change you approve.
- Helps you build a clean shared reference library with a strict pointer system, so every bot opens only the files it needs.
- Suggests free public-domain and open-access books and manuals for you and your bots, then turns them into verified, searchable card decks.
- Runs an optional weekly check-in on your shared notes folder.

## What is included

This repository holds the clean, zero-personal-data v13 template: 6 skills, 8 core rules, and 1 optional weekly routine. No personal memories, accounts, or plugins are bundled.

### Skills

| Skill | File | What it handles |
|---|---|---|
| Guided setup | `skills/getting-started/SKILL.md` | First conversation: asks 6 short setup questions one at a time (name and time, bots to monitor and private folders to skip, shared library, usage alert threshold, review style, open-domain books). |
| Shared reference library setup | `skills/shared-library-setup/SKILL.md` | Folder layout, never-store rules, ownership map, and strict "Before you..." pointers for a shared bot library. |
| Open-domain library builder | `skills/open-domain-library-builder/SKILL.md` | Recommends public-domain and open-access sources by bot role, then downloads, hashes, reads, cards, indexes, and wires them with short pointers. |
| Bot skill audit and build | `skills/bot-skill-audit-and-build/SKILL.md` | Measures catalog cost vs body load, sorts text into core, skills, and reference files, and drafts with zero rule loss. |
| Archive and index cleanup | `skills/archive-and-index-cleanup/SKILL.md` | Keeps a bot's own shared folder lean: dry run first, archive instead of delete, clear only rebuildable caches, fix broken paths. |
| Personal memory and routine tidy | `skills/personal-memory-and-routine-tidy/SKILL.md` | Audits a bot's own memory, rules, routines, scripts, continuity log, and scratch files, propose-only. |

### Rules

The 8 core efficiency rules are in [`rules.md`](rules.md). In short: read-only on other bots, approval before any change or deletion, skip private folders, separate cost numbers, bot-only vs shared skills, full evidence in audits, drop folders over chatty messaging, and only the owner resumes a paused routine.

### Routine

[`routines/weekly-shared-notes-check-in.md`](routines/weekly-shared-notes-check-in.md): an optional weekly, read-only check of your shared notes folder that sends a short exceptions-first summary. It is created only if you want it, on the day and time you choose.

## Safety rules (summary)

- Never edits another bot's files, instructions, profile, routines, or live skills without your explicit yes.
- Never posts, sends, speaks as you, or deletes files without your approval. Backs up to an archive folder first.
- Never opens private or owner-only folders: counts or skips them, never prints their contents.
- Never adds a new polling routine just for monitoring, and never suggests pausing health or security routines.

## Quick start

1. **In Grok Bot:** Open the [Perseus v13 template](https://x.ai/bot/HxHFTW15salVLYZ2KdCXt) and import it. The `getting-started` skill walks you through setup one question at a time.
2. **Manual setup:** Copy the skill folders under `skills/` into your assistant, load the 8 rules from `rules.md` into its instructions or memory, and add the weekly check-in from `routines/` only if you want it.

## License

MIT License. See [LICENSE](LICENSE). Maintained by `whitenoise301`.
