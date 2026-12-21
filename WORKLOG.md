# WORKLOG

**Nothing goes live without Mostfa's explicit OK.** No publishing, no deploying, and no push that changes what visitors see, unless he approved that specific thing. Building locally is fine.

This file is the shared ground truth for every assistant working on this repo. **Read it before you touch anything.**

## Rules

1. Read this file first. Claim what you are about to work on in **Working now**, with your name and a timestamp.
2. Stay inside your claim. Do not edit files someone else has claimed.
3. When you finish, move your item to **Done** with the date and what changed.
4. Log every push in **Changelog**: date, who, what, commit.

## Working now

| Who | What | Since | State |
| --- | --- | --- | --- |
| Instinct | Restyle all 88 videos (44 Arabic + 44 English) in the new cream/green card style, original card counts. Arabic grammar u1–u17 rebuilt and verified (/downloads/u<N>gram_new.mp4, slides /downloads/slides_g<N>orig, plans /tmp/gar_u<N>gram.json); u18–u22 next; then the 44 English; the 22 Arabic lessons wait for new Orus narration. Nothing published until all 88 are done. | 2026-12-20 | in progress |

## Done

| Date | What changed |
| --- | --- |
| 2026-12-17 | 44 English edition videos live with corrected card timing (`videos/en/`) |
| 2026-12-17 | u4 Arabic lesson video rebuilt and verified (`videos/cards/u4.mp4`) |
| 2026-12-18 | Arabic grammar videos u1–u22 built and verified locally (card timing, coverage 93–100%, no gaps over 13 s). Not published; the site still serves the old masters. |
| 2026-12-18 | Muse applied and published the new lean s0 with Mostfa's explicit approval to publish live: 7 stations (letters/spelling+email, hello/intro, numbers, money/price, time/days, dialogue alone, training alone), a per-station drill opening on its own page, fresh questions on every retry, and save-one-question-as-image. Follow-ups still open: audio clips for many new items, explanation videos for hello/money/time/dialogue/training, gateway dialogue recording, and PDF updates. Grammar-video work untouched. |
| 2026-12-21 | Word audio: the 238 missing vocabulary word clips are in (`a/pk-5.bin`, 1,230,102 bytes, one mp3 per word, 16 kHz mono 24 kbps, same Charon voice as the library). `CLIPIDX.w` went 978 -> 1216 in `index.html` and `audioidx.js`; the 978 old entries and their offsets are untouched, the new ones all point at pack 5. No PDF, card-timing, conversation-video, video or release change. |

## Changelog

| Date | Who | What | Commit |
| --- | --- | --- | --- |
| 2026-12-17 | Instinct | Added WORKLOG.md | this commit |
| 2026-12-17 | Instinct | Added REFERENCES.md: reference links, product requirements, video and PDF rules, publish rule, fixed bugs, current state | this commit |
| 2026-12-17 | Instinct | Rewrote REFERENCES.md: one entry per reference (type, link, where used, decisions, gaps) plus copyright note | this commit |
| 2026-12-18 | Instinct | Finished Arabic grammar videos u1–u22 locally; moved the claim to Done | this commit |
| 2026-12-20 | Instinct | WORKLOG state note for the 88-video restyle (recoverable if a run dies) | this commit |
| 2026-12-18 | Muse | Published lean s0 (7 stations, per-station drill page, changing questions, save question as image) with Mostfa's explicit live-publish approval | this commit |
| 2026-12-21 | Instinct | Added 238 missing word clips as `a/pk-5.bin` and extended `CLIPIDX.w` 978 -> 1216 in `index.html` and `audioidx.js` | this commit |

## Repo map

- `index.html` — the single-page app (lessons, grammar, dialogues, video grid).
- `audioidx.js` — index of the dialogue audio files.
- `a/` — dialogue audio, `dlg-u<N>.mp3`.
- `a/pk-1.bin` … `a/pk-5.bin` — packed word/sentence clips (offset+length in `CLIPIDX`); pack 5 holds the 238 clips added 2026-12-21.
- `p/` — Arabic lesson PDFs, including the grammar lesson PDFs (`deutsch-a1-ar-lesson-u<N>gram.pdf`).
- `pdfs/` — conversation PDFs, `deutsch-a1-ar-conv-u<N>.pdf`.
- `posters/` — conversation video thumbnails, `conv-u<N>.jpg`.
- `videos/` — conversation videos, `conv-u<N>.mp4`.
- `videos/cards/` — Arabic lesson card videos, 22 files (`u1.mp4` … `u22.mp4`).
- `videos/en/` — English edition, 44 files (`u<N>en.mp4`, `u<N>gramen.mp4`).
- `videos/grammar/` — Arabic grammar card videos (`u1gram.mp4`, `u2gram.mp4`). These exist in the repo but are **not** referenced by `index.html`; the site still points at the older grammar masters.
