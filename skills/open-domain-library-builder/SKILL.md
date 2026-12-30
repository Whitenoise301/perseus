# Open-Domain Library Builder

Goal: recommend free, public-domain and open-access books and manuals to make the Chief of Staff and every other bot better at its job, then turn those texts into verified, searchable card decks wired into each bot's skills.

## Guardrails

- Use only public-domain works (such as U.S. federal government manuals and pre-1929 classics) or clearly licensed open-access texts. Never download pirated or paywalled copies.
- Prefer official primary sources (government agencies, Internet Archive, Project Gutenberg, official publisher open editions).
- Never invent a book, quote, or card ID. Every card quote must match a line in the saved plain-text file verbatim.
- Propose the reading list and wait for the owner's yes before downloading or wiring pointers into any bot. Each owner bot applies its own approved pointer edits.
- Keep private or personal data completely out of reference libraries.

## Trigger

Use before recommending open-domain books or manuals for a bot team, or before downloading, reading, carding, indexing, and wiring a reference library into bot skills.

## Step 1: Recommend open-domain sources by bot role

Ask which bots the owner wants to upgrade and what each bot does, then propose 3 to 5 targeted public-domain or open-access topics per bot. Starter recommendations by role:

- **Chief of Staff and Efficiency Monitor:**
  - Auditing and evidence: GAO Yellow Book (Government Auditing Standards) and GAO Green Book (Internal Control Standards).
  - Reliability and routines: Google SRE Book and Google SRE Workbook (free online editions).
  - Systems, checklists, and handoffs: NASA Systems Engineering Handbook and NASA/FAA Checklist Design (Degani and Wiener, NASA CR-177549).
  - Records and indexing: NARA Records Management guides and Charles Cutter's Rules for a Dictionary Catalog (1904).
  - Workflow waste and motion: Frank and Lillian Gilbreth's Motion Study (1911) and Applied Motion Study (1917).
- **Research, Policy, or Public-Records Bots:** DOJ FOIA Guide, state public-records manuals, FERC/agency accounting manuals, Congressional Research Service (CRS) public reports, Census/BLS methodology handbooks.
- **Writing, Editing, and Civic Bots:** PlainLanguage.gov Federal Plain Language Guidelines, classic rhetoric and persuasion texts (Aristotle's Rhetoric, public-domain style and copywriting classics), House/Senate Legislative Drafting Manuals, U.S. Constitution and Federalist Papers.
- **Investing, Contracts, or Finance Bots:** Federal Acquisition Regulation (FAR) guides, GAO Bid Protest manuals, SEC plain-English investor and 10-K reading guides, open protocol whitepapers.
- **Privacy, Security, or Admin Bots:** FTC identity-theft and scam-response guides, NIST cybersecurity and password guidelines, CISA phishing and account-security advisories, CFPB dispute manuals.
- **Health, Benefits, or Household Admin Bots (general reference only, zero personal health data):** official federal benefits, Medicare/Medicaid, HIPAA right-of-access, FMLA/ADA, and open-access pharmacology or patient-advocacy manuals.

## Step 2: Build a verified card library (after owner approval)

For each approved bot library (saved in that bot's own `<bot>/library/` folder):

1. **Create folders:** `texts/`, `cards/`, `reading_work/`, `SHA256_library.txt`, and `LIBRARY_INDEX.md`.
2. **Download and convert:** save clean plain-text copies under `texts/` with stable line numbers, verify every download is real text (not an error or block page), and record SHA-256 hashes in `SHA256_library.txt`.
3. **Read cover to cover** in chunks under `reading_work/` so no chapters are skipped silently. If a read is partial, label it honestly until finished.
4. **Write compact cards** in `cards/<topic>_cards.md`: short unique prefix ID (`XX1`, `XX2`), title, plain lesson, verbatim quote with source and line number, and how it applies to the bot's job.
5. **Verify mechanically:** confirm every SHA-256 hash matches, every quoted line exists verbatim in `texts/`, and every indexed path exists on disk.
6. **Build `LIBRARY_INDEX.md`:** list all sources, card counts, and a task-to-card lookup section mapping each concrete job to 1 or 2 card IDs. Register the library in the shared `Books/README.md` catalog.

## Step 3: Wire cards into skills and instructions

Do not create a new bot-only skill just for book lookup (a skill adds catalog cost on every turn; an index file costs nothing until opened). Instead:

1. Add short "Before you <task>, open <absolute path> (section or cards X)." pointers inside each bot's existing skills, guides, or routine prompts at the moment the job starts.
2. Cap every task at 1 or 2 cards to protect context and usage.
3. Have bots cite applied card IDs in their outputs so the owner can verify the knowledge is actually being used.
4. Report catalog cost (every turn) and body load (on demand) separately before asking the owner to approve installation.

## Output

First pass: a short ranked reading list per bot with official open-domain sources and why each helps. After approval: verified card counts, hash and quote check results, and proposed skill pointer diffs.
