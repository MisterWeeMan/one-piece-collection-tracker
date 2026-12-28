# CLAUDE.md — One Piece collection tracker

Personal hobby project.

## How to work here

- Reply to the user in Italian, in plain short sentences. Explain a technical term the first time it appears (the user is learning). Code, identifiers, **code comments** (JS, CSS, HTML, tests, scripts), **test names** (the title string of each `test('...')`), commit messages and PR text: English (user's rule, 2026-11-05: all code is English, new and old). Only the **UI strings** shown to the user stay Italian; a comment that quotes a UI string keeps the Italian label in quotes.
- Smallest correct change, reuse what is there, no new dependency or build step unasked (the app is deliberately a single static page). `ponytail:` comments in the code mark known shortcuts; keep that style.
- **Every feature must be designed for both PC and mobile** (user's rule, 2026-11-05): the user uses the app on both. Layout, touch targets and navigation must work at phone width and on desktop; the existing UI already has a responsive nav (bottom bar on phone), follow it.
- **Out of scope: collection value and card prices** (user's rule, 2026-11-13). The user is not interested: never propose or build price, value or market-data features, and do not pull prices into the catalog.
- Never commit, push or open a PR unless asked. Discuss an idea before editing; say whether a change is in or out of scope.
- Never print or commit secrets or tokens. The Firebase web config in `index.html` is public by design (access is limited by Firestore rules), leave it as is.
- Keep each file's line endings: `index.html`, `.gitignore` and `scripts/build-catalog.mjs` are LF in the index and CRLF in the working copy (`core.autocrlf=true`); newer files (`logic.js`, `tests/`, `CLAUDE.md`) are LF in both, and a new file is written as LF. Never bulk-convert line endings; check with `git ls-files --eol`.

## What it is

A static web app to track a One Piece TCG (trading card game) collection: checklist per set, decks, statistics, card detail dialog with images and variants (parallel, alternate art, promo). UI in Italian. Hosted on GitHub Pages from `main`: https://misterweeman.github.io/one-piece-collection-tracker/ — **pushing to `main` deploys**, so test before pushing.

## Files

- `index.html` (~1900 lines): the app — CSS, markup and two scripts (plus the `logic.js` tag). No framework, no bundler, `var` and ES5-style functions in the main IIFE.
  - Main script: state, rendering, `localStorage` persistence (`op-collection-cards`, `op-collection-meta`), filters, detail dialog. For the pure logic it only keeps thin wrappers (`var L = window.OPLogic`) that pass `state`/`meta`/`Date.now()` to `logic.js`.
  - `<script type="module">` at the end: Firebase (Google login + Firestore sync) loaded from the gstatic CDN, exposed to the main script through `window.fbInit`. One Firestore document per user (`users/<uid>/data/collection`) holding the whole snapshot as a JSON string; ~1 MiB limit.
  - Meta data for sync: `deleted` tombstones (without them a deletion is undone by merging with another device) and `history` per day.
  - `SET_RELEASE_ORDER`: manual list of set prefixes, newest first. **Add the new set code here when a set is released** (last commit did that for EB05).
- `logic.js`: pure logic, no DOM/`localStorage`/Firestore, ES5 with `var`, English comments. Loaded by `index.html` with a classic `<script src="logic.js">` (exposes `window.OPLogic`) and by the tests with `require('../logic.js')` (CommonJS: no `package.json` needed). Functions take data and `now` as parameters. New pure logic goes here, not inline in `index.html`. Not in it: filters, sorting, rendering, `SET_RELEASE_ORDER`. Caching risk: GitHub Pages caches files ~10 minutes, so right after a deploy that changes `logic.js` a browser may briefly mix a new `index.html` with an old `logic.js` (app broken until it refreshes); no `?v=` on the tag on purpose.
- `tests/*.test.js`: `node --test` suites (`cards`, `merge`, `decks`) using Node's built-in runner, no dependency. The old `scripts/check-deck-parser.mjs` was replaced by `tests/decks.test.js`.
- `card-catalog.json` (~570 KB, one line): generated, do not hand-edit. Per card code: structured data and the list of versions with the TCGplayer product id used for images. Loaded by the app with `fetch`; if missing the detail dialog still works without images.
- `scripts/build-catalog.mjs`: regenerates the catalog from https://tcgcsv.com (daily mirror of the TCGplayer API). Run with `node scripts/build-catalog.mjs` (Node 18+) when a new set comes out, then commit `card-catalog.json` together with `index.html`. It sets a descriptive User-Agent (the service rejects Node's default with 401) and waits between requests: keep both. Card effect text is deliberately not copied.
- `.github/workflows/update-catalog.yml`: every night at 02:00 UTC (and on demand from the Actions tab) runs `build-catalog.mjs`, then `scripts/check-catalog.mjs` (refuses a catalog with lost codes, fewer versions, bad ids or fewer than 1000 codes), and commits `card-catalog.json` straight to `main` only if its content changed (`generatedAt` is ignored). The bot's commits mean `main` can be ahead of the local copy: `git pull` before committing. If the check fails the run goes red and nothing is committed.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: make the app installable on Android (PWA). Icons are PNGs drawn from the inline SVG icon in `index.html`; if the icon changes, regenerate them.
- `sw.js`: service worker registered by `index.html`. Network-first for same-origin GET files (online: always the latest version; offline: copies from the last online visit), so there is no cache version to bump on deploy. Firebase SDK and card images are not cached. **When a new top-level file becomes part of the app, add it to `FILES` in `sw.js`.** Only tested on the local server (offline reload); install and offline use on the real phone need the user.
- `.gitignore` ignores `.claude/` (local Claude Code settings).

## Run and test

- No build. The catalog `fetch` does not work from `file://`, so the detail dialog images need a web server; propose one only if a change touches that. Do not set up a local server unasked.
- **Test strategy (user's decision, 2026-11-05; implemented):** automated tests on the pure logic with Node's built-in runner (`node --test`), no dependency, no npm package. Pure logic = code that decides what is stored or computed without touching the screen: sync merge with `deleted` tombstones, deck import parsing, missing-cards calculation.
  - That logic lives in `logic.js`, loaded by `index.html` with a `<script>` tag (still no build); tests live in `tests/`. This is the one accepted exception to "the whole app is `index.html`".
  - **TDD (user's rule, 2026-11-05):** new or changed logic of that kind is built test-first, using the `mattpocock-skills:tdd` skill (invoke it with the Skill tool before writing the code). One failing test in `tests/`, see it fail, the least code in `logic.js` to make it pass, repeat; refactor only when green. A bug in the logic starts with a test that reproduces it. The test and the code ship in the same change.
  - TDD does not apply to UI, rendering, filters, the thin wrappers in `index.html`, the catalog or docs: there is nothing to test automatically, so describe the manual checks instead. If a UI change also needs new logic, put that logic in `logic.js` and do it test-first.
  - TDD decides the order, `ponytail` decides the size: one small test per behavior, no test for trivial changes, no extra abstractions "to make it testable". If the skill suggests something that breaks this file (new dependency, real data in tests, browser automation), this file wins.
  - Run `node --test` before saying a change is done and before any push (a push deploys).
  - **Tests never touch real data:** in-memory objects and made-up cards only, no `localStorage`, no Firestore, never the user's collection.
  - The UI is not covered by tests. After a UI change describe what to check by hand (desktop and phone width, checklist, detail dialog). Google login and sync need a real browser session with the user's account: ask the user to test them.
  - Not chosen: browser automation (Playwright), because it adds dependencies and maintenance. Reconsider only when the UI is stable, and discuss it first.
- Wishlist and trade list were removed from the app (user's decision, 2026-12-28). Cards may still carry the old `wishlist` and `trade` keys: nothing reads them, leave them in the stored data.
- Data safety: `localStorage` and Firestore hold the user's real collection and decks. Never change the stored format without discussing a migration first: `op-collection-cards` entries, `op-collection-meta` and `op-collection-decks` in `localStorage`; the `collection` and `decks` documents in Firestore.

## Git workflow

- Remote `origin`: https://github.com/MisterWeeMan/one-piece-collection-tracker (private; fetched and pushed over SSH, see below). Default branch `main`.
- **Only `main`; never create branches, and no PRs** (user's rule, 2026-11-05; the user is the only user of the app). Commit and push directly on `main`, only when asked. Short English commit subjects in the imperative ("Add EB05 to release-order table"). A push to `main` deploys the site, so say so before pushing. Old feature branches were deleted; do not recreate them.
- **Never push with the work account.** The work account `UMattiaBano` belongs to ExSVN; this repo is the personal `MisterWeeMan` one. On this PC (checked 2026-12-15) `gh` has only `UMattiaBano` logged in and the hook `.claude/hooks/check-gh-account.mjs` does not exist, so the old rule "`gh auth status` must show `MisterWeeMan`" cannot be met and does not apply to `git` here. Local git identity is set in this repo only (`Mattia`, personal email); do not change global git config.
- **Pull first.** The nightly workflow commits `card-catalog.json` to `main` by itself, so `main` can be ahead of the local copy: run `git pull` before working on the repo and before any push.
- **The repo uses SSH, not HTTPS** (`origin` = `git@github.com:MisterWeeMan/...`). The local `.git/config` sets `core.sshCommand` to a dedicated write deploy key (`~/.ssh/MisterWeeMan-one-piece-tracker`, `IdentitiesOnly=yes`), so `gh` is not involved in pushes. Before every push check that `ssh -F /dev/null -i ~/.ssh/MisterWeeMan-one-piece-tracker -o IdentitiesOnly=yes -T git@github.com` answers `Hi MisterWeeMan/one-piece-collection-tracker!`; if not, stop and tell the user, never fall back to another key.

## Google login and Firestore rules

- The app shows only a login screen until a valid Google sign-in exists. Only the user's own account may enter, and that is enforced by the Firestore rules, never by code: do not write an email or an allow-list in the page.
- A device remembers one successful sync in the `localStorage` key `op-auth-ok` so the app opens offline; logout or a denied login clears it.
- Login and sync have only been tested with a fake Firebase API. Ask the user to test the real Google popup (especially on mobile) and any change to the rules.
- The rules live only in the Firebase console, not in the repo (confirmed by the user, 2026-11-05). Last version the user pasted: one rule, `match /users/{uid}/{document=**}` with `allow read, write: if request.auth != null && request.auth.uid == uid`, so no validation of fields or size. If a task needs other rules, or they may have changed, ask the user; never assume.
