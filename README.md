# Zama Prompts Archive

Permanent, dated archive of every prompt, blueprint, specification and reference image Mohd sends for his works.
Started 2026-12-22 on his instruction: "Mere all promt all data save karte raho permanent" (save all my prompts and all my data permanently).

## What is in here

- `prompts/<work>/` — one directory per work. Files are named `YYYY-MM-DD-<description>.<ext>`, with the date the item was received.
- `MANIFEST.tsv` — every archived file with its original filename and the SHA-256 of the original, so the archive can be checked against what he actually sent.
- `INDEX.md` — one line per item: date received, work, source channel, path and what it asks for.

## Rules

1. Files are stored byte-for-byte as received. Nothing is edited, trimmed or reformatted.
2. Nothing secret is stored here: no tokens, passwords, API keys, keystores or customer personal data. Prompts, blueprints, reference images and specifications only.
3. Every new prompt, blueprint, spec or reference image for any work is added here when it arrives, without being asked, with its `INDEX.md` line.
4. Large items stay in the repo unless they outgrow it; the backup copy lives on Hugging Face.

## Which repo is which
- `zama-prompts` (this repo): his specifications, blueprints, master prompts and reference images, one directory per work.
- `zama-archive`: the works archive (what each work is, its links, its status and its full record) plus the Zama Archive site.
