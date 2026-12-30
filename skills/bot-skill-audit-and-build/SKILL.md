# Bot Skill Audit and Build

Goal: keep always-loaded text short and put how-to steps where they load only for that job. Propose only. The owner bot applies approved text.

## Guardrails

- Read-only on other bots' files, routines, and live skills. Never open private or owner-only folders (medical archives, private security logs, raw research archives): count or skip, never print.
- Never delete without the owner's explicit yes. Back up to archive/ first and register the move in the index in the same step. Backups of private or personal routine prompts stay in the bot's own private folder.
- Messages or FYIs to other bots contain no private personal data, codes, passwords, or account numbers.

## Trigger

Use before proposing to trim a bot's core instructions, split a repeated how-to into a skill, audit or build a bot skill, or write a pointer.

## Audit and build stages

1. **Measure waste first.** Catalog cost = name plus description chars times the number of bots that see the skill, paid every turn. Body load = full skill body chars, paid only when the skill opens. Report both as separate numbers, never one. If a count could not be made, say "not checked".
2. **Choose scope.** A skill earns a catalog slot only if the job repeats across sessions and saves real load or prevents a real error. Otherwise keep an on-demand file in the bot's own folder behind a one-line pointer. One bot uses it: bot-only scope. Several bots use it: shared user scope.
3. **Sort every block of text:**
   - Identity, safety, privacy, approval, and never-do rules stay in the always-loaded core, spelled out in full.
   - A repeatable job of about 2 to 7 stable steps goes in a skill or on-demand file behind a one-line pointer.
   - Lookup tables, history, and past decisions go in a reference file searched on demand, never read whole.
   - A mistake the owner corrected twice becomes one short rule.
4. **Draft with zero rule loss and progressive disclosure:**
   - Keep each core skill well under 12,000 chars and move long tables into references/.
   - Write each description in 150 to 180 chars, starting with "Before you" plus one concrete task. Avoid vague triggers like "when needed".
   - Put guardrails inline so the skill is safe when loaded alone.
   - Write pointers as "Before [specific task], open [exact file or skill]."
   - Honest failure: write "not checked", never "clean", when a step did not run.
   - Clean up temporary staging files before finishing.
5. **Two gates before install:** wording review (by the owner or their chosen reviewer) and operational review by the owner bot (routine names, memory conflicts, headroom, and cross-skill pointers). Bring the signed-off package to the owner for the final yes. The owner bot installs it, never you.
6. **Roll out and verify:** roll out one bot at a time starting where it disturbs least, keep dated backups, and test one request built to check that the new rule holds.

## Output

A before-and-after table (block, current location, proposed location, pointer wording, characters saved), followed by the exact proposed text, backup path, and test check.
