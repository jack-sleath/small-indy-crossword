# Global Leaderboards (TODO)

**Goal:** When you finish a puzzle you can post your time to a shared leaderboard for that
puzzle (the daily, or any `?seed=` puzzle in any theme) and see where you rank. Sharing a
link shares its leaderboard: everyone who plays it is compared on the same board.

## Player-facing behaviour

- The completion modal gains a **name box** and a **Submit to leaderboard** button.
- **First time ever:** the box is empty.
- **After a name is submitted:** it is saved in localStorage (`leaderboardName`) and the box
  is pre-filled with it from then on. It can be edited for future submissions.
- **Today's entry can be renamed:** while it is still the same UTC day the score was posted
  (for the daily: while that daily is still today's puzzle), the player can change the name
  on their entry. Renaming also updates `leaderboardName` in localStorage.
- **Old entries are locked:** once the UTC day rolls over, an entry keeps the name it had.
  Changing the stored name never touches past entries, only today's and future ones.
- One submission per puzzle per device: store a random `leaderboardDeviceId` in localStorage,
  send it with each submission, and remember submitted puzzles locally so the button
  becomes "Submitted ✓" (the server also rejects duplicates).
- The modal (and a leaderboard link on the daily page) shows the top N times plus your rank.
- **Ranking:** fastest time first; equal times are broken by fewest letters revealed.
  Assisted solves are allowed and ranked the same way (no separate list), with the
  revealed count shown next to the time.

## Backend (jacksbox)

The site today is static nginx only, so this needs a small API.

- New container (e.g. `small-indy-api`, Node on `node:24-alpine`, or .NET like PeeTerritory)
  in `.deploy/docker-compose.yml`, on networks `mongo_default` (DB) and `tunnel`.
- Own MongoDB user scoped to its own database (e.g. `smallindy`), never admin. Credentials
  in an `.env` on the server only.
- Expose it either as `/api/*` proxied by the existing nginx container (same origin, no
  CORS; simplest) or as its own tunnel hostname.
- Collection `scores`: `{ puzzleKey, name, timeSec, revealedCount, deviceId, createdAt }`,
  where `puzzleKey` is `daily-<dayNumber>` or `seed-<poolSlug>-<seed>`. The seed only
  encodes word ids (`src/utils/seed.js`) and the theme comes from `?pool=` (default
  `guardian`), so the same seed in two themes can be different puzzles: the key needs both.
  Anyone who opens a shared link (same seed + pool) lands on the same leaderboard.
  Unique index on `{ puzzleKey, deviceId }`, index on `{ puzzleKey, timeSec, revealedCount }`
  (the leaderboard sort order).
- Endpoints: `POST /api/scores`, `GET /api/scores/:puzzleKey?limit=20` (+ the caller's rank),
  `PATCH /api/scores/:puzzleKey` `{ deviceId, name }` to rename your own entry. The server
  refuses the rename unless `createdAt` is in the current UTC day (and, for `daily-*`, the
  day number is today's). Never return `deviceId` from the GET, since it is what proves ownership.
- Rate-limit by `CF-Connecting-IP`; validate name (trim, 1–20 chars, basic profanity/control-char
  filter) and time (reject impossibly fast, e.g. < 5 s, and absurdly long).
- Add the DB to the nightly backup (`mongo-backup.sh` already dumps the whole instance, so
  this is automatic) and homepage labels for the new container.

## Known limits

- Times are reported by the client, so a determined person can fake one. Fine for a
  casual friends game; sanity limits + rate limiting cover accidents and lazy abuse.
  A stronger version could have the API re-derive the solution from the seed (the solver
  in `src/utils` is plain JS) and require the submitted grid to match.
- Offline (PWA) solves: queue the submission and retry when back online, or just hide the
  submit button while offline.

**Done when:** finishing a puzzle offers a name box (empty the first time, pre-filled after),
submitting posts the time to the jacksbox API, the modal shows that puzzle's leaderboard, today's entry
can be renamed, and entries from earlier days can't.
