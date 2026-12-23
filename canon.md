# Canon: Deterministic Scripture Verification Gate

**Author:** Timothy Moore  
**System role:** Scripture verification gate for [faithfulness.xyz](https://faithfulness.xyz)

Canon checks scripture instead of writing it. It verifies citations against a public domain Bible, refuses copyrighted translations, and holds anything it cannot confirm.

## Overview

Canon is the scripture gate for [faithfulness.xyz](https://faithfulness.xyz). It writes less and checks more. Devotionals, posts, Togetherness replies, and sermon transcripts pass through it before anything is published. It quotes a named public domain translation, flags passages churches do not read the same way, and leaves a line blank rather than paraphrase or invent a verse.

## What It Does

- Finds citations in a draft, including ranges and books like 1 John, and fetches that exact passage.
- Compares a nearby quotation to the fetched text. The result is exact, a paraphrase, a mismatch, or unchecked.
- Returns **pass**, **review**, or **hold**. Hold is not publishable. Missing verses are not filled in.
- Refuses copyrighted texts (NIV, ESV, and the rest) until a real license is connected. A note that you intend to license one does not unlock the words.
- Grades a sermon transcript as **pass**, **low pass**, or **fail**, with a match percentage and the reasons. One missing or invented verse fails the sermon even when the percentage is high.
- Keeps a short log: date, reference, verdict, and whether a person approved it. The draft itself is not stored.
- Turns a Faithfulness midday devotion into review drafts for X, TikTok, Instagram, and LinkedIn. The verse in the draft is the verse that was supplied.

Public domain texts it can quote in full: KJV, WEB, ASV, Darby, Douay-Rheims 1899, Bible in Basic English, and Young's Literal Translation (New Testament on the primary API).

## Architecture

TanStack Start, React 19, and Vite. Server routes live next to the UI, and Nitro builds the production server.

The check is deterministic. No model writes scripture.

1. A parser pulls references out of the draft. The longest book name wins, so a lone "I" before John is not read as First John.
2. Each reference is fetched from [bible-api.com](https://bible-api.com). If that site does not answer, Canon asks [getBible](https://api.getbible.net) for the same public domain translation. If the first site says the verse is not there, the spare is not allowed to fill it in.
3. Quotations are matched to the nearest citation and compared by normalized token overlap.
4. A fixed catalog adds disagreement flags. The flag is a note, not a ruling.
5. A decision tree sets the verdict. Transcripts then get a gated score: wording earns the percentage, and any hard failure forces a fail.

Checks are logged in Postgres when `DATABASE_URL` is set, and embedded PGLite otherwise. Schema lives in `migrations/` and is applied on deploy and on local startup. Manual transcript names stay in the browser and are not part of the log.

## API

| Method | Path | Use |
|---|---|---|
| `POST` | `/api/scripture/check` | Check a draft or transcript |
| `GET` | `/api/scripture/verse` | Fetch one reference |
| `GET` | `/api/scripture/translations` | List what Canon will and will not quote |
| `GET`, `POST` | `/api/scripture/log` | Read the log, or mark a row approved |
| `POST` | `/api/social/generate` | Build midday captions from today's devotion |
| `POST` | `/api/social/receive` | Accept a devotion payload and return review drafts |

Display only the verse text a response returned. If `publishable` is false, do not post it.
