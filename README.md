# The Hailey Edit — Corpus Data

External corpus data for **The Hailey Edit** (https://the-hailey-edit.vercel.app/), a Hailey Bieber English-immersion study app.

## What lives here

- `corpus.json` — the full corpus: verified Hailey Bieber speech excerpts with YouTube source, exact start/end timestamps, length tier, language functions, signature chunks, Chinese translation, nuance notes, everyday-English equivalents, pronunciation notes, original practice sentences, and intonation markup.

## Read URLs (public, CORS-enabled)

- Raw (recommended — reflects pushes immediately): https://raw.githubusercontent.com/claudiaxinxi-design/hailey-edit-corpus/main/corpus.json
- CDN: https://cdn.jsdelivr.net/gh/claudiaxinxi-design/hailey-edit-corpus@main/corpus.json — note: jsDelivr caches branch files and can lag behind pushes (observed 2026-11-27: still served the previous version minutes after a push + purge). Prefer the raw URL for freshness checks; use the CDN for cached production reads where a lag is acceptable.

## Data rules

- `meta` carries `corpusVersion`, `updatedAt`, `entryCount`, and a `changelog` of what each version added.
- Entry `id`s (`e1`, `e2`, …) are **permanent and never renumbered** — user favorites and study progress key off them.
- Every quote is extracted from the source video's real captions and verified; nothing is written from memory. Caption errors and speaker-attribution caveats are recorded in each entry's `flags`.
- Intonation items carry a `basis` marker: `observed` (verified from the actual recording) vs `inferred` (teaching inference). The seed corpus was extracted from caption text, so its intonation material is inference unless explicitly marked otherwise.

## Who maintains what

- Corpus content (this file): maintained by Muse on a Mon/Wed/Fri update cycle — new Hailey Bieber videos plus back-catalog interviews/podcasts.
- The website/frontend: maintained separately by Codex; it fetches this JSON at runtime, so corpus updates need no redeploy.

Writes to this repository are restricted to a fine-grained token scoped to this repo only (Contents: read/write).
