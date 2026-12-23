# 📚 GRE Vocabulary — 10 Words a Day

A personal, mobile-first GRE vocabulary learning web app built from Barron's 333 high-frequency words list (333 entries; *Strut* appears twice with two senses, merged into one card — 332 cards).

**Live:** https://pentaguinltd.github.io/gre-vocab/

## Features
- 10 new words per day from 23 December 2026, mixed starting letters, fixed assignment in `words.json`
- Flashcards with IPA, Bangla meaning, definition, word family, collocations, grammar pattern, tone, synonyms/antonyms, example + Bangla translation, audio pronunciation
- "My sentence" box per word, Easy / Hard / Forgot marking
- Quiz: English→Bangla, Bangla→English, fill in the blank
- Spaced review after 1, 3, 7, 14 and 30 days; mixed test (10/20/50); weak-words list
- Progress (learned, accuracy, streak), search, dark mode
- Progress saved in `localStorage`, with Export/Import backup

## Fonts
- Bangla: **Hind Siliguri** (Indian Type Foundry, SIL OFL 1.1), self-hosted from the official GitHub source (github.com/itfoundry/hind-siliguri) instead of Google Fonts.
- English: **Source Serif 4** (SIL OFL 1.1), self-hosted.

## Data
All word data lives in `words.json`. Each card keeps the source file's original meaning (`sourceMeaning`); where that meaning looked wrong or incomplete, a `reviewFlag` note is included and shown in the app.
