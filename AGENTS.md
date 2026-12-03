# Emoji Guessr — project notes

The full reference for working on this repo. The README is the short human intro; keep it short and put detail here.

Live at <https://emojiguessr.io> (also `https://emoji-guessr-e99da.web.app`). Firebase project `emoji-guessr-e99da`. Public repo: <https://github.com/tpankaj/emoji-guessr> (MIT).

## Working conventions (from the owner)

- **American spelling** everywhere: code, UI text, docs and commit messages ("color", "gray").
- **Commit only when asked**, and **split unrelated changes into separate commits** — never one big dump. If a file mixes changes, stage partial versions.
- **Do housekeeping without asking:** tick or update a PR's test-plan items and description once the work is verified or changes, and clean up temporary files, secrets and background processes (emulators) you started.
- **Deploy only when asked.** `npm run deploy -- --force` (non-interactive) is how deploys have been run.
- **Commit messages and code must never contain a draft or unlisted puzzle** (answer, pinyin, meaning or emoji clue), or an unlisted quiz's random id — the repo is public. The commit hooks check this; don't bypass them.
- **Commit messages must not mention copyright, IP, or other games.**
- **Never put real puzzle answers in tests.** Use obvious fixtures (the tests use 测试题目 / 🧪📝).
- Don't name other word games anywhere in the project, and keep the game's look its own.

## Layout

```
web/                 Vite + Preact + TypeScript site (Firebase Hosting, served from web/dist)
functions/           Cloud Function `api` (Node 22, us-central1): quiz loading, scoring, tokens, logs
  src/game.ts        validation (validateQuiz), release rules (checkUpdate), revisions, aliases, releasing (planPromotion), guess handling
  src/store.ts       QuizStore: loads + validates + caches quizzes and aliases from Firestore
  src/token.ts       HMAC-signed progress tokens
  src/types.ts       Quiz / Question types (server only — never import from web/)
scripts/
  quiz.mjs           npm run quiz: list / new-id / upload / promote / download / delete
  quiz-secrets.mjs   shared by both leak checks: loads quizzes/, ALLOWED_PHRASES
  check-leaks.mjs    website leak check (runs in npm run deploy)
  check-commit-leaks.mjs  git commit leak check (run by .githooks/)
.githooks/           pre-commit + commit-msg hooks (enable with npm run setup:hooks)
firestore.rules      deny-all for clients; only the function (admin) reads quizzes
quizzes/             git-ignored local quiz files (working copies; Firestore is the source of truth)
.emulator-data/      git-ignored local Firestore data, saved when the emulators stop
```

## Architecture and invariants

- **Simplified and traditional both count.** `score()` converts guess and answer to simplified one character at a time (`toSimplified` in `functions/src/scoring.ts`, OpenCC data via `opencc-js`, including Taiwan and Hong Kong variants), so 摸魚 solves 摸鱼 and lengths never change. Store answers in simplified; the answer card shows the stored form.
- **Zhuyin (注音)** isn't stored: `toZhuyin` (`functions/src/zhuyin.ts`) makes it from the answer's characters when the answer is revealed, with `pinyin-pro` (characters → pinyin, choosing a polyphonic character's reading from its word) and `pinyin-zhuyin` (pinyin → zhuyin). It uses dictionary tones (no 一/不 tone changes), and every tone mark, the neutral-tone dot included, follows its syllable. The answer card shows it under the pinyin, with each tone mark raised to its syllable's top right; progress saved before it existed has none, and the card leaves the line out.
- **Answers never reach the browser before a puzzle ends.** `GET /api/quiz/<id|latest>` returns only `{id, revision, previousIds, latest, questions: [{id, emoji, length, maxGuesses}]}` (`latest` = newest released quiz id, which tells the page whether to look for a "Newer quiz" link; `previousIds` = the quiz's old random ids, see Quiz lifecycle). `GET /api/quizzes` returns `{latest, quizzes: [{id, count, draft?, unlisted?}]}`, newest first, for the archive (ids and puzzle counts only). Live it lists released quizzes only; the emulator also lists drafts and unlisted quizzes, flagged. `POST /api/guess {quizId, questionId, guess, token}` returns `{marks, solved, done, guessesUsed, token, reveal?}`; `reveal` (answer, pinyin, zhuyin, meaning) only when solved or out of guesses. There is no hint.
- **Progress needs no database.** The token is `base64url(JSON {v: quizId, q: questionId, n: guessesUsed, done}).HMAC-SHA256` with secret `TOKEN_SECRET`. Tokens are bound to quiz + question (a token issued under a quiz's old random id still counts after it is released). Replaying an older token can grant extra guesses but never the answer; this is accepted (honor system, like clearing localStorage).
- **Quizzes live in Firestore**, collection `quizzes`, document id = quiz id, fields `published` (bool), `listed` (bool), `revision` (whole number ≥ 1) and `questions` (array). Every puzzle requires `id`, `emoji`, `answer` (Chinese characters only), `pinyin`, `meaning`, `maxGuesses` — no defaults. The id is either a number (`"1"`, `"2"`, …) or a random 10-character id (`UNLISTED_ID` in `game.ts`, made by `npm run quiz -- new-id`).
- **Quiz lifecycle.** A number is given out only when a quiz is released, so numbers never have gaps and `/` and the archive are the numbered quizzes only.

  | Stage | Id | published | listed | Who can play it |
  |---|---|---|---|---|
  | Draft | random | false | false | you, in the emulator (live it 404s, guesses are rejected) |
  | Unlisted | random | true | false | anyone with the `/q/<random>` link; not on `/` or in the archive |
  | Released | next number | true | true | everyone; `/` opens the first one the player hasn't finished (the highest number if all are done) |

  `validateQuiz` enforces it: a numbered quiz must be published and listed, a random-id quiz can never be listed. `npm run quiz -- promote <random-id>` releases a quiz in one transaction (so two releases can't take the same number): it writes the quiz under the next number (keeping its revision) and leaves an **alias** at the old id, a document `{movedTo: "<n>"}`. Aliases are permanent. The server resolves them in `findQuiz`, so `/q/<old>` loads quiz `<n>` (and the page rewrites the address to `/q/<n>`), `GET /api/quiz/<n>` returns the old ids as `previousIds`, and guesses and tokens made under the old id are accepted. Share text for a random-id quiz reads `Emoji Guessr (unlisted)` instead of `#<id>`. Unlisted is obscurity, not access control: anyone with the link can play and pass it on.
- **Revision.** `npm run quiz -- upload` owns `revision`: it goes up by one when an edit would make saved progress wrong (a puzzle's id, emoji, answer or guess limit changed, or puzzles added, removed or reordered), never goes down, and a higher number in the file raises it by hand (e.g. to push out a meaning fix to testers who already finished that puzzle). The page keeps the revision with saved progress and starts the quiz over when they differ. Progress saved before revisions existed has none, which counts as revision 1, so current players keep theirs.
- **Caching:** `QuizStore` reloads at most every 5 minutes live (every request in the emulator), shares concurrent loads, drops invalid quizzes and aliases (logged as `invalid_quiz`) and falls back to the last good set if a reload fails. A newly published quiz can take up to 5 minutes to appear; a newly released quiz can take up to about 6 minutes to show as `latest` or in the list `/` picks from (5-minute server cache plus the 60-second CDN cache below).
- **Navigation**: `/archive` lists the released quizzes newest first, with the player's status from localStorage (not started / in progress / solved count). It's linked from the header's list button, the end-of-quiz "More quizzes" button and the not-found page. `/` asks `/api/quizzes`, picks the oldest released quiz not finished in localStorage (`firstUnfinishedId`), and falls back to `latest` if the list fails to load. An older quiz shows "Newer quiz: #<n>" under the header, linking the oldest newer released quiz not finished in localStorage (`nextUnfinishedId`); it's hidden once all newer quizzes are finished, and falls back to `latest` if the list fails to load. Every link is a full page load (no client router); `App` picks the page from `location.pathname`.
- **Released quizzes are permanent.** Never unpublish, delete, or change a numbered quiz's puzzle count/order/ids/emoji/answers/maxGuesses — shared links and saved progress depend on them. Fixing pinyin/meaning is fine. `checkUpdate` enforces this in `npm run quiz`; `--force` overrides (owner used it once, pre-launch, to trim quiz 1). Quizzes with a random id, drafts and unlisted alike, can be edited, unpublished and deleted freely.
- **API caching** (chosen per response in `functions/src/index.ts`): `GET /api/quiz/<id|latest>` for a numbered (released) quiz, including when requested by an old random id, and `GET /api/quizzes` send `public, max-age=0, s-maxage=60`. Browsers never cache (a stale copy once showed "NaN guesses left"); the Firebase Hosting CDN keeps the response 60 seconds and purges on every deploy, which keeps function load down. Released quizzes are frozen, so this is safe. Random-id quizzes (editable, revision bumps), all errors and every `POST /api/guess` stay `no-store`, as does everything in the emulator.
- **Saved progress** is per quiz in localStorage (`emoji-guessr:progress:<quizId>`, with the quiz `revision`); `emoji-guessr:help-seen` remembers the How to play popup. On load, progress from another revision is dropped, and if nothing is saved under the quiz's id, progress saved under one of its `previousIds` moves over (so testers keep their place after a release). `?reset` clears progress, on localhost only. **Start over:** a "Start over" button in the quiz bar (once a guess is made) and a ↺ button on each started archive row erase that one quiz's saved progress (and any under its `previousIds`) after a confirm popup. It is local only, with no server call: a guess without a token counts as a first guess, so it's the same honor system as clearing localStorage.
- **Share text**: `Emoji Guessr #<id>  <solved>/<total>` (`Emoji Guessr (unlisted)` for a random id), one line per puzzle (`1. 🟩🟨 🟩🟩`, ❌ if failed), then `https://<origin>/q/<id>`. No emoji clues, no characters.
- **Colors** are the project's own palette (jade / gold / warm gray on warm neutrals), defined as CSS variables in `web/src/styles.css`.

## Commands

```bash
npm run install:all     # install functions/ and web/ dependencies
npm run setup:hooks     # git config core.hooksPath .githooks (once per clone)
npm test                # vitest in functions/ (game, validation, release rules, store) and web/ (saved progress, share text)
npm run build           # functions (tsc, clean lib/) + web (tsc + vite)
npm run emulators       # build, then functions + hosting + firestore emulators on demo-emoji-guessr
npm run dev             # Vite at :5173, proxies /api to the functions emulator
npm run check:leaks     # website leak check
npm run deploy          # test + build + check:leaks + firebase deploy (functions, hosting, firestore:rules)
npm run quiz -- <list | new-id | upload <files…> | promote <id> | download <id|all> | delete <id>> [--emulator] [--yes] [--force]
```

## Dependency notes

- `functions/package.json` has `"overrides": { "rimraf": "^6.1.4" }`. Google's Firestore client (`@google-cloud/firestore` → `google-gax` 5.x and `gaxios` 7.1.x) lists `rimraf` 5 but never calls it, and `rimraf` 5 pulls in vulnerable `glob` 10 / `minimatch` 9. The override clears those Dependabot alerts without changing any Google library version. **Remove it** once `firebase-admin`'s Firestore dependency no longer depends on `rimraf` (check with `npm ls rimraf --prefix functions`).
- Prefer this kind of targeted override over `npm audit fix` when the fix would downgrade libraries.

## Local development details

- To run the app: start `npm run emulators` in the background, wait for "All emulators ready" in its output, then open <http://localhost:5050> in the browser. Don't commit tool-specific launch configs (e.g. `.claude/` is git-ignored).
- Emulators: hosting `:5050`, functions `:5001`, firestore `:8080`. Always run under the **demo project** `demo-emoji-guessr` (pinned in the npm script) so local testing can never touch live resources; `web/vite.config.ts` proxies to `/demo-emoji-guessr/us-central1/api`.
- The Firestore emulator needs Java; the npm script puts `$(brew --prefix openjdk)/bin` on PATH.
- Needs `functions/.secret.local` with `TOKEN_SECRET=<random>` (git-ignored).
- The local database starts empty: `npm run quiz -- upload quizzes/*.json --emulator`. Data is saved to `.emulator-data/` only when the emulators shut down cleanly (Ctrl+C); killing the process skips the save, and the next start comes up empty. To wipe it: `curl -X DELETE "http://127.0.0.1:8080/emulator/v1/projects/demo-emoji-guessr/databases/(default)/documents"`.
- The site can load before the function emulator is ready and show "Couldn't load the quiz"; wait for "All emulators ready" and retry.
- Cloudflare analytics never loads on localhost.

## Managing quizzes (live)

- `npm run quiz` uses Google Application Default Credentials: `gcloud auth application-default login` with the account that owns the project (the owner has done this). Live writes ask for confirmation unless `--yes`.
- **Publishing flow:** `npm run quiz -- new-id` → write `quizzes/<random-id>.json` with `published: false, listed: false` (no `revision`; the script adds it) → test with `--emulator` at `localhost:5050/q/<id>` → set `published: true` and upload to make it an unlisted quiz, playable by its link (send the link to testers; fix feedback by editing and uploading again) → `npm run quiz -- promote <id>` to release it as the next number (the old link keeps working and testers keep their progress). No deploy needed. `promote` also renames the local file to `quizzes/<n>.json`.
- `upload` refuses a numbered file that isn't the next number, a numbered draft, and a listed random-id quiz; it prints when an edit will restart players' progress (revision bump) and when a publish is unlisted.
- `delete` works on anything with a random id, never on numbered quizzes or aliases. `download all` refreshes the local files (and so the leak checks).

## Leak checks

Both read the local `quizzes/` files and skip with a warning if there are none.

- **Website** (`check-leaks.mjs`): fails if any quiz's answer, pinyin or meaning is in `web/dist`; warns on single answer characters.
- **Commits** (`check-commit-leaks.mjs` via hooks): blocks added lines or commit messages containing a **draft or unlisted** puzzle's answer, pinyin, meaning or full emoji clue, or the random id of a quiz that has one. Anything also in a released quiz counts as public and passes (a released quiz's old random id is no longer in `quizzes/`, so it passes too). Takes ~0.06s.
- `ALLOWED_PHRASES` in `quiz-secrets.mjs` lists UI phrases that contain an answer but are fine (下次加油！, 加油！).
- Git history was rewritten once to remove a draft puzzle that had been committed; don't reintroduce answers.

## Auto deploy (GitHub Actions)

`.github/workflows/deploy.yml`: every push and pull request runs `npm ci`, `npm test` and `npm run build`. Pushes to `main` (and manual runs) then deploy functions, hosting and Firestore rules with `firebase deploy --force --non-interactive`, one deploy at a time. Quizzes aren't deployed; they're managed with `npm run quiz`.

- **No stored keys.** GitHub signs in through Workload Identity Federation: pool `github`, provider `github-oidc`, which only accepts tokens where `repository == 'tpankaj/emoji-guessr'` and `ref == 'refs/heads/main'`. Repo variables `GCP_WORKLOAD_IDENTITY_PROVIDER` and `GCP_DEPLOY_SERVICE_ACCOUNT` point the workflow at them.
- **Deploy account** `github-deployer@emoji-guessr-e99da.iam.gserviceaccount.com` has: Cloud Functions Developer, Firebase Hosting Admin, Firebase Rules Admin, Firebase Viewer, Service Usage Consumer, Secret Manager Viewer, Artifact Registry Reader, and Service Account User on two accounts only: the function's runtime account (`846603703445-compute@developer.gserviceaccount.com`) and the App Engine default account (`emoji-guessr-e99da@appspot.gserviceaccount.com`), which the Firebase CLI checks on every functions deploy. It has no database access.
- **Actions are pinned to commit SHAs**, each with a trailing version comment (`uses: actions/checkout@<sha> # v7.0.1`), so a moved or hijacked tag can't change what the deploy job runs. Dependabot (github-actions, weekly) bumps the SHA and the comment together. Pin any new action the same way.
- **No leak check in CI** (the quiz files aren't in the repo). The commit hooks and a local `npm run deploy` still run it.
- `firebase-tools` is pinned in the workflow; bump it alongside the local CLI.
- Deploying from your machine with `npm run deploy` still works.

## First-time setup (already done for the live project)

1. Firebase project on the **Blaze** plan, with a budget alert in Google Cloud Billing.
2. `firebase login`, `firebase use --add` (sets `.firebaserc`).
3. Firestore database: `firebase firestore:databases:create "(default)" --location=nam5` (permanent location; the project uses nam5, Standard edition). The Firestore API may need enabling first — creating the database in the Firebase console does both.
4. `openssl rand -hex 32 | firebase functions:secrets:set TOKEN_SECRET --data-file=-`
5. `npm run deploy`, then upload quizzes with `npm run quiz -- upload quizzes/*.json`.
6. Custom domain: Firebase Hosting → Add custom domain (apex + `www` redirecting to apex); DNS at Namecheap (A + TXT records from Firebase; delete Namecheap's parking CNAME/URL redirect). Don't use Namecheap's URL redirect (no HTTPS).

## Analytics and logs

- **Cloudflare Web Analytics** (cookie-free): token in `web/src/analytics.ts`; the beacon loads after the URL settles on `/q/<id>`, `/archive` or the not-found page, never on localhost.
- **Function logs** are structured, one line per request, with `jsonPayload.event` = `quiz_load`, `quiz_list` (archive opened), `guess` (quizId, questionId, guess text, guessNumber, solved, done), `guess_rejected` (warning, with reason), `not_found`, `error`, `invalid_quiz`. Never log tokens or player-identifying data. Logs are kept 30 days by default; this volume stays inside Cloud Logging's free allowance. View: Firebase console → Functions → Logs, or Logs Explorer:

| What | Query |
|---|---|
| All game events | `resource.labels.service_name="api" AND jsonPayload.event:*` |
| Quizzes opened | `jsonPayload.event="quiz_load"` |
| Archive opened | `jsonPayload.event="quiz_list"` |
| Every guess | `jsonPayload.event="guess"` |
| Puzzles solved | `jsonPayload.event="guess" AND jsonPayload.solved=true` |
| Puzzles failed | `jsonPayload.event="guess" AND jsonPayload.done=true AND jsonPayload.solved=false` |
| One puzzle | `jsonPayload.event="guess" AND jsonPayload.quizId="1" AND jsonPayload.questionId=2` |
| Possible tampering | `jsonPayload.event="guess_rejected" AND jsonPayload.reason="Invalid progress token"` |
| Server errors | `jsonPayload.event="error"` |
| Broken quiz data | `jsonPayload.event="invalid_quiz"` |

## Security notes

- Firestore rules deny all client access; the database is reachable only by the function's service account and project members (via console, `gcloud`, the Firebase CLI).
- The owner's ADC file (`~/.config/gcloud/application_default_credentials.json`) grants project access — never copy or commit it.
- **Headers** are set for every path in `firebase.json`: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`, `Strict-Transport-Security: max-age=31536000; includeSubDomains`, `Cross-Origin-Opener-Policy: same-origin` and `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`. HSTS deliberately has no `preload`: preloading is a hard-to-undo commitment for the whole domain and its subdomains, so it is the owner's call. The site uses none of the features the Permissions-Policy turns off (sharing uses Web Share and the async clipboard, which it doesn't cover) and opens no popups, so COOP `same-origin` breaks nothing.
- **Content Security Policy** is enforced as `Content-Security-Policy` (it was report-only first; a full round on the live site showed no violations). It allows only our own origin plus what the site loads: the Cloudflare beacon (`static.cloudflareinsights.com` script, `cloudflareinsights.com` connections) and Google Fonts (`fonts.googleapis.com` styles, `fonts.gstatic.com` fonts). Preact sets inline styles through the browser's style API, which a CSP doesn't restrict, so there is no `'unsafe-inline'`. Anything not listed is blocked, so after a deploy that touches the site's loads, play a round on the live site with the console open. Any new third-party script, font or API host must be added to the policy first.
- Function `maxInstances: 10` caps cost from request floods while leaving headroom for traffic spikes (it was 5, which returned 429s to real players once saturated); App Check was deliberately not added.
- Function `memory: "512MiB"` and `concurrency: 20` (default is 80) limit the damage from oversized request bodies: the functions framework parses the JSON body before our handler runs, so the input caps in `request.ts` apply too late, and a parsed body can take several times its size in memory. A few huge concurrent POSTs could otherwise exhaust a 256MiB instance and fail every request on it. This is a mitigation, not a hard guarantee (a worst-case body of many tiny objects can still take hundreds of MB to parse). Costs a bit more per second than 256MiB.
- Secrets that must never be committed: `functions/.secret.local`, service-account JSON, `.env*`, `.runtimeconfig.json` (all git-ignored). The Cloudflare token and Firebase project id are public by design.
