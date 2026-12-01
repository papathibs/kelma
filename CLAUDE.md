# Kelma — notes for Claude

Kelma is a flashcard app for learning Moroccan Darija. Kyle built it for himself, for friends who are learning, and for his kids' Standard Arabic homework (shared iPad, one profile each).

Live: https://papathibs.github.io/kelma/  · Public copy (planned): papathibs.github.io/kelma-learn

## How to work with Kyle

- **Plan first.** Never build straight away. Give a short plan and ask "Build it?". Build only after he says yes.
- **Publish only when he says "publish" or "yes"** to a publish question. Commit locally before that. If a hook says there are unpushed commits, don't push — tell him it's waiting.
- **One question at a time**, in plain text. He answers by voice. No question lists, no multiple-choice cards.
- **Few words, no jargon.** No praise or encouragement. If an idea is weak, say so and why.
- Suggestions are offered as options, not pushed.
- When you send screenshots, blur or remove personal info.

## Content rules

- **Never write Darija** in the app, the instructions files, or anywhere users will see it. Darija comes from users and native speakers only. Fake test data in tests is fine.
- Users never tag cards by hand. Anything that needs sorting is worked out by the app.
- Bible material: orthodox evangelical Protestant sources only.
- The public copy (kelma-learn) must not include the quotes or the RRI question-card library.

## How the app is built

- One file: `index.html` (all HTML, CSS, JS in one IIFE). No build step, no framework.
- Version: `const INSTR=…, APP_VERSION=…;` near the top. **Every release: bump `APP_VERSION` and `V='kelma-vNN'` in `sw.js` together.** `sw.js` only deletes its own old caches.
- `SITE` config line: `{id, public, home, statsUrl}`. `statsUrl` is Kyle's Google Apps Script web app (weekly reports to his Google Sheet). Don't change it unless he asks.
- Storage: IndexedDB, one database per profile (prefix `DBP`). Stores: notes, cards, audio, meta, revlog, decks. The audio store also holds pictures (`<noteId>|pic`) and Inbox recordings (`ibx|<id>`).
- `instructions.txt` — what users paste into Claude to make decks (currently v14; `INSTR` must match). `instructions-school.txt` — the kids' Standard Arabic version.
- `library/` — shared decks (`index.json` + zips). `kits.html`, `guide.html` — help pages.
- `tools/build-public.py <kelma-learn clone> [statsUrl]` builds the public copy: removes quotes, empties the library, and refuses to build if private strings remain.

## Main features (so you don't rebuild them)

Spaced review with stages (started → growing → well); decks from Claude, WhatsApp chats (with order checks and edit-before-import), files and the Library; pictures as meaning; audio per card, with swapping audio between cards; Focus practice (Flashcards or Games: Match pairs, Listen and pick, Speed round, Build the sentence); ➕ Add a phrase → 📥 Inbox (record, ask a friend via WhatsApp, move to a deck); multiple profiles; backups; weekly report per profile (usage + card text, never audio or pictures; off switch in Settings; decks can be labelled 📘 Standard Arabic).

## Testing

Test every change before saying it's done: run the page in Playwright (Chromium, phone-sized viewport), click through the changed flow, and check for page errors. For report tests, serve the site locally with `statsUrl` pointing to a local endpoint that logs POSTs. Never send test data to Kyle's real Sheet.

## Publishing

```
git fetch -q origin main:refs/remotes/origin/main && git rebase -q origin/main && git push -q origin HEAD:main
gh run list -R papathibs/kelma -L 1   # wait for "completed success"
```
Commit messages start with the version, e.g. `v79: …`, and say why, not just what.

## Open items

- **Public site:** waiting for Kyle to create the empty public repo `papathibs/kelma-learn`. Then build with `tools/build-public.py`, push after "publish", and walk him through turning on GitHub Pages.
- **Reports:** v78 resends every profile once. Confirm rows reached the Sheet (Reports, Cards, Collected tabs).
- **Souk collectibles** (random reward pictures, separate from milestone badges): item list is in a Claude Sheet; 10 test pictures made. Undecided: keep drawing in that style or use a design app.
- **Maybe:** add "Add a phrase" to the tutorial (plan first).
- Kyle to test real mic recording and the WhatsApp share on his iPhone.
