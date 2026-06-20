# Project Structure Plan

This document defines the recommended layout for the repository.

## Root layout

```text
from-zero-to-cores3/
  README.md
  article.md
  docs/
  records/
  code/
  assets/
```

## Folder meaning

### `docs/`

Use this folder for long-term documentation that should stay easy to find:

- project structure
- roadmap
- architecture notes
- design decisions
- migration notes

### `records/`

Use this folder for chronological development logs:

- stage summaries
- experiment notes
- debugging records
- hardware test notes
- lessons learned

Recommended naming:

- `2026-06-uiflow2-first-step.md`
- `2026-06-arduino-voice-remote.md`
- `2026-06-esp-idf-vad-notes.md`

### `code/`

Use this folder for source code and code snapshots:

- Arduino sketches
- ESP-IDF projects
- helper scripts
- cloud-side utilities

Suggested internal structure:

```text
code/
  arduino/
  esp-idf/
  cloud/
  scripts/
```

### `assets/`

Use this folder for supporting files:

- screenshots
- photos
- audio samples
- diagrams

Suggested internal structure:

```text
assets/
  images/
  audio/
  diagrams/
```

## Writing rule

Keep the repository readable for future you:

- one topic per file when possible
- short file names
- clear dates
- clear stage boundaries
- no unnecessary duplication

## Practical recommendation

When you add a new stage, write the record first, then place the code beside it.

That makes the repository easier to review later and easier to turn into a blog post or a public portfolio.

