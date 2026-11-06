# Book Club

Vite + React SPA on a Convex backend. Auth via `@convex-dev/auth` (component
mounted at `/auth`). The frontend is served by the `@convex-dev/static-hosting`
component, which owns `/` on the deployment's `.convex.site` domain.

## Mobile app (`mobile/`)

Expo (SDK 57) React Native app, chat-feed-first design (`convex/feed.ts`
composes check-ins, submissions, and summaries into the timeline). **Live
against the dev deployment** with Convex Auth v2 (username+password, tokens
in expo-secure-store); how the wiring works — including how the shared
`convex/_generated` import resolves from outside `mobile/` (a `metro.config.js`
redirect, *not* the `onDemandFilesystem` experiment, which breaks `eas update`)
— is documented in `mobile/NOTES-auth.md`. Shipping to
the club is `mobile/DISTRIBUTION.md`. Push notifications are live
server-side via the `@convex-dev/expo-push-notifications` component
(`convex/notifications.ts`): submission/your-turn pushes, a per-user daily
reminder cron (15-min interval), and opt-in star announcements. Before shipping
anything, `cd mobile && npm run preflight` (typecheck, dependency integrity,
local export, and an export from a copy of only `mobile/` — the conditions EAS
builds under).

## Deploying (hosting)

The app is hosted on Convex static hosting. **The club runs on the personal dev
deployment** (`dev/ian-macartney` = `secret-barracuda-975`), live at
https://secret-barracuda-975.convex.site — that's what `mobile/app.json`'s
`extra.convexUrl` points at, and it must stay that way.

`.env.local` selects it, so the deploy scripts follow it — check that before
shipping, because `npm run deploy:dev` ships wherever `.env.local` points
(`npx convex deployment select dev` puts it back). The `auth-test` mirror
(`upbeat-ermine-211`) that used to live here is dead as of 2026-08-30; its
lesson stands for any second deployment in this project, though — **pushing
app code to one starts its crons**, which bill clouds and push real
notifications to real phones (that happened 2026-08-14 → 08-19).

Re-deploy **only when your changes are stable** — i.e. `npm run typecheck`
passes and you've verified the change works. Then:

```bash
npm run deploy:dev
```

This pushes the backend (`convex dev --once`) and then builds + uploads the
frontend to the **dev** deployment (`static-hosting upload --dev --build`). The
`--build` step runs `npm run build`, which typechecks first, so a broken build
will not ship.

**Every deploy tags the commit it shipped** (`scripts/tag-release.sh`, wired into
the deploy/ship scripts) so "what's actually running?" is answerable from git.
Kinds: `web-dev`, `backend-dev`, `mobile-ota`, `mobile-build`.
`npm run releases` lists them newest-first. Because publishing bundles the
*working tree*, the scripts refuse to ship a dirty tree — commit first, or
`ALLOW_DIRTY=1 npm run …` to ship
untagged (then the deployed code exists nowhere in git, so don't).

Notes for agents:
- **Don't re-deploy after every edit.** Static hosting is a publish target, not
  a dev server. During active work use `npm run dev` (Vite HMR + `convex dev`).
  Deploy once when a unit of work is stable.
- **Coordinate in shared workspaces.** If another thread is mid-edit on backend
  files (e.g. `convex/books.ts`) the typecheck in `npm run build` may fail.
  Don't deploy until the tree is stable. To ship just the frontend past a known
  backend type error, bypass the typecheck:
  `static-hosting upload --dev --build-command "npx vite build"`.
- **Production** (separate `descriptive-bullfrog-96` deployment) is not wired to
  a script yet. Ship prod deliberately with `static-hosting deploy` (targets
  prod, runs the full typechecked build).
- Static routing: the component owns `/`; auth keeps `/auth`; any app-owned
  `convex/http.ts` routes live under `/api` (see `convex/convex.config.ts`).

For an admin helper or other backend-only change, after the checks above and
confirming `.env.local` targets the club's dev deployment, deploy and tag from
the repo root without uploading a web bundle:

```sh
npm run ship:check && npx convex dev --once --typecheck enable && npm run tag -- backend-dev
```

When unrelated work is uncommitted, use a clean detached worktree of the
intended commit for a release. Install its dependencies, provide its own
gitignored deployment environment, and run the release checks there. Do not
include another task's edits just to satisfy the clean-tree check.

# Data administration guide

The club rules: daily pushups Mon–Sat while a book is active (⭐ = did them, ⛈ = didn't = 1 cloud,
silence = 2 clouds), one book at a time read in rotation (2 calendar days per
section, 2 clouds per late day, skips cost 2 extra), most clouds at book end
owes the punishment. Declaring yourself **off the grid** up front (out of
service) buys a ⛈ per day away instead of silence's 2 — reading deadlines are
untouched. Auth v2 docs snapshot: `.context/auth-v2-docs.md`.

Between books there are no push-up obligations, push-up reminders, or daily
penalty posts. `convex/lib/reading.ts` checks historical reading periods for
the rollover's catch-up window; the local finish day excuses missing reports
but preserves reports already submitted. Live books carry optional start/end
timestamps for timezone boundaries; imports use their recorded dates. The
daily quote is freely available during breaks. The daily reminder also nudges
members who haven't nominated in an open poll, once per local day at their
chosen time (even Sundays/breaks); off-grid members and ghosts are excluded.
`pushups:clearBreakPenalties` previews by default and repairs at most 32 days,
preserving real reports, obligations in other clubs, and frozen book results.

Reminder details: `reminderSentDay` and `nominationReminderSentDay` are separate
per-user local-day markers, preserved across settings edits. Checking in does
not satisfy a nomination; simultaneous outstanding reasons share one push.
Delivery rechecks preferences and whether the book/poll still needs action.
There is no immediate club-wide push when someone nominates. Members must
have a daily reminder time enabled and a registered, unpaused push token to
receive the nudge. Tests live in `convex/reminders.test.ts`.

**This deployment holds the club's real data** (8 years imported from
iMessage). Never insert test data; verify reads with queries before writes.

## The club

Club: "Push Up Club" — id `kh7bzpeb6gfb3ty6s1qwhqe3kh8b4fhe`.

| Name  | Username | Timezone | iMessage handle |
|-------|----------|----------|-----------------|
| Peter | peterdmacartney@gmail.com | America/Denver | +13033358826 |
| Henry | Schoony | America/Los_Angeles | +15038960704 |
| Billy | Bward006 | America/New_York | +13157203272 |
| Ian S | iansugg@gmail.com | America/Denver | +13039468395 |
| Ian M | Ian M | America/Los_Angeles | "me" in exports |
| Tucker | Tucker | America/New_York | +12696153899 — **ghost**: ex-member (2018–2021) with a `role: "ghost"` membership; watches the club (feed, library, standings) but accrues nothing, and is excluded from every reading rotation. His row is cited by 305 checkins, 12 books, 28 sections — never delete or merge it |

Watch out: "Schoony" is HENRY's username (not a Billy nickname). "Pete" =
Peter. Admin mutations match members by display name OR username,
case-insensitive (see `memberByName` in `convex/setup.ts`).

## Data model conventions

- **Days are strings** (`yyyy-MM-dd`) in the *member's own timezone*, never
  UTC. Convert timestamps with the member's tz before writing. Helpers:
  `convex/lib/days.ts`.
- **Clouds ledger** (`clouds` table): `pushups_storm` = 1 (self-reported ⛈),
  `pushups_missed` = 2 (silence on a required day), `section_late` = 2/day
  past due, `section_skip` = 2 (someone covered your section). Pushup clouds
  have no `clubId` (they count in every club); section clouds carry
  `clubId`/`bookId`/`sectionId`.
- **Off-grid periods** (`offGridPeriods`, inclusive `fromDay`/`toDay` in the
  member's tz, ≤ 90 days each, not club-scoped since pushups aren't):
  `convex/offgrid.ts` is the member API (`declare` — future-dated only,
  `update` — start is fixed once a period is under way, `cancel`, `mine`,
  `forClub`, `viewerStatus`); the Club tab drives it. Declaring bills nothing; the
  hourly rollover settles each day away as ⛈ (1 cloud) instead of missed (2),
  so a member who turns out to have signal can still report a ⭐ and beat their
  own commitment. `clubs:home` exposes `offGrid` per member.
- **Finished books freeze their result** (`books.result.tallies` +
  `loserIds`). Historical standings never recompute from the ledger when a
  result exists — to fix an old standing, patch `result`, don't touch clouds.
- Sections are sequential: only the first unsubmitted one is "current". Due
  day = previous submission day + 2, in the assignee's tz. The hourly cron
  (`convex/rollover.ts`) bills late days and missed pushups idempotently;
  `submitSection` also settles outstanding late days at submission time.
- **Write-ahead drafts** (`sections.draft`): the assignee of a *future*
  section can bank quotes + thoughts now (`books:saveDraft`, undo with
  `books:discardDraft`). `releaseDrafts` posts them the instant the section
  before them lands — and chains, so a run of pre-written sections unspools
  in one mutation. The hourly cron calls it too, as a backstop, *before*
  billing late days so a book that should have moved on isn't charged.
  Released write-ups carry `submission.draftedAt` and read "written ahead"
  in the feed; the next reader's "you're up" push is suppressed when their
  draft is about to fire. Saving a draft on a section that turns out to be
  current already submits it on the spot and returns `"submitted"`.
  Pairs with off-grid: bank the section, keep the deadline.
- **Check-ins are final** after a short grace: `pushups:undo` takes back a
  report (and its ⛈ cloud) within `UNDO_WINDOW_MS` (12s server-side, clients
  offer 10) to catch a mis-tap; after that `pushups:submit` refuses a second
  report for the day. That's what makes the quote a reward for committing.
  Undoing re-locks the quote. Later mistakes are an admin fix
  (`setup:backfillCheckin`). ⭐️ announcements are scheduled for the end of
  the window (`pushups:announceStar`), so a mis-tap doesn't push to the club.
- **Quote of the day** (`convex/quotes.ts`): the club's own submitted quotes,
  split one-per-row into a `quotes` deck, each holding a random `sort` in
  [0,1). Every day takes the next `sort` above the highest day already minted
  (`dailyQuotes`), wrapping at the end — a shuffled deck, so nothing repeats
  until all ~825 have run, and new submissions drop in at a random spot. The
  cursor is the *max* minted day, not the previous calendar day: members
  straddle timezones, so two days can be in play, and stepping from "the day
  before me" would deal both the same card. Minted by the hourly cron (so
  Sundays get one too), gated server-side on having checked in — an unearned
  client is never sent the text. Ghosts always see it; they owe no pushups,
  so they could never earn it.
- **How a submission becomes quotes** (`splitQuotes`): a blank line always
  separates two pulls. A bare newline only does when the text so far has
  *finished* (no quote mark left open, ends in closing punctuation) and the
  next line *opens* with a quote mark. That pair of conditions is load-bearing:
  requiring the mark keeps unquoted verse whole, and requiring the finish keeps
  a passage that runs over lines, or quotes dialogue inside itself, from being
  cut at the inner quote. Bullets are always their own pull. Length band is
  20–1000 chars. Until 2026-09-11 this split on *every* newline, which shattered
  180 passages into fragments — the club spent that day looking at "and tricks
  so deeply, you refuse to stop", line 6 of a seven-line Odyssey passage.
- **The club can veto a quote.** 👍/👎 (`quotes:react`) aren't just an
  opinion: the moment a quote stands at more 👎 than 👍 it leaves the deck and
  the day it's showing on is dealt the next card, mid-day, for everyone. The
  retirement is one-way — taking the 👎 back doesn't restore it, since the
  day is gone either way and the next pass through the deck is years out.
  Undo a bad veto with `setup:hideQuote {"hidden":false}`.

## Admin mutations (`convex/setup.ts`, all via `npx convex run`)

These are internal admin functions. Use names or stored IDs as shown in each
example; the section-repair helpers preview by default.

```sh
# Fix or record a check-in for a specific local day (REPLACES the existing
# row + its pushup clouds — safe for corrections):
npx convex run setup:backfillCheckin \
  '{"clubId":"<club>","userName":"Billy","day":"2026-07-21","status":"missed"}'
# status: "star" (0 clouds) | "storm" (1) | "missed" (2)

# Record a section submission that happened off-app (next unsubmitted section
# only; bills late days up to that day, removes cron overbilling dated after
# it, chains the next due day, finishes the book on the last section):
npx convex run setup:backfillSubmission \
  '{"bookId":"<book>","sectionIndex":3,"byName":"Ian M","day":"2026-07-26","quotes":"…","thoughts":"…"}'
# If byName ≠ assignee it records a skip (+2 clouds to the assignee).

# Start a book with explicit rotation/suggester/backdate:
npx convex run setup:startBookAsAdmin '{"clubId":"<club>","title":"…",
  "punishment":"…","suggestedByName":"Peter",
  "rotationNames":["Peter","Henry","Billy","Ian M","Ian S"],
  "sectionTitles":["Book 1","…"],"startedDay":"2026-07-20"}'

# Expand a mistakenly grouped breakdown before any section has writing or
# cloud charges. Previews by default; repeat with dryRun:false to apply.
# Preserves existing section IDs, rotation, first deadline, and punishment;
# also updates the poll's saved setup. Refuses a stale expectedTitles list.
npx convex run setup:expandBookSections '{"bookId":"<book>",
  "expectedTitles":["Reader A: 1-2, 5-6","Reader B: 3-4, 7-8"],
  "sectionTitles":["1–2","3–4","5–6","7–8"]}'

# Reorder the same readers before any writing or section charges exist.
# Defaults to preview; dryRun:false updates all assignments and saved setup,
# preserving section IDs, titles, and the first deadline.
npx convex run setup:reorderBookRotation '{"bookId":"<book>",
  "expectedRotation":["<readerA>","<readerB>"],
  "rotation":["<readerB>","<readerA>"]}'

# Ghosts: watch the club, owe nothing, never in a rotation. Creates the
# membership if the user has none — the path for giving an ex-member access:
npx convex run setup:setMemberRole \
  '{"clubId":"<club>","userName":"Tucker","role":"ghost"}'   # or "member"

# Delete a duplicate identity from an accidental second sign-up. Refuses
# unless the row is unreferenced everywhere, so it can't eat a real member:
npx convex run setup:deleteOrphanUser '{"userId":"<usersId>"}'

# Change the username someone types to sign in. Refuses if another row already
# answers to it (by name or username) or if another account has claimed it:
npx convex run setup:renameUsername \
  '{"clubId":"<club>","userName":"Tucker","newUsername":"Tucker"}'

# File an off-grid absence relayed outside the app. Backdating is allowed here
# (the member-facing offgrid:declare is future-only): it replaces overlapping
# periods and rewrites already-settled silence into the ⛈ the absence buys.
# fromDay defaults to the member's today, toDay to fromDay:
npx convex run setup:setOffGrid \
  '{"clubId":"<club>","userName":"Peter","fromDay":"2026-08-03","toDay":"2026-08-10","note":"no signal"}'
# Drop periods overlapping a range (default: today onward). Clouds already
# billed for days away stay — undo those with backfillCheckin:
npx convex run setup:clearOffGrid '{"clubId":"<club>","userName":"Peter"}'

# Build the quote deck from submissions already on record. Idempotent per
# section; batched, so run until "remaining" comes back 0:
npx convex run setup:indexQuotes '{"clubId":"<club>","limit":200}'
# Retire a bad quote (never comes up again; days it already ran on still show
# it). Pass hidden:false to put it back:
npx convex run setup:hideQuote '{"quoteId":"<quotesId>"}'
# Re-split every submission against the current splitQuotes and reconcile the
# deck. Reconciles rather than rebuilds: an unchanged row keeps its _id, its
# place in the shuffle, its hidden flag and its reactions. What a deleted
# fragment leaves behind turns on what the club was reacting to: a 👎 or a veto
# on a fragment judged the splitting, not the writing, so both go with it and
# the repaired passage enters the deck unjudged; a 👍 moves onto whichever pull
# swallowed the text (deduped — several liked fragments can land in one
# passage); and dailyQuotes are re-pointed, since a dangling quoteId throws on
# quotes:react. Batched; dryRun reports without writing:
npx convex run setup:reindexQuotes '{"clubId":"<club>","dryRun":true}'
npx convex run setup:reindexQuotes '{"clubId":"<club>","limit":100}'
# Today's quote is a dud — hide it and deal the next card. Moves FORWARDS
# only: the replaced card falls behind the cursor until the deck wraps.
npx convex run setup:rerollDailyQuote '{"clubId":"<club>","day":"2026-08-07"}'
# Pass hide:false when the card was fine and only the *pick* was wrong — e.g.
# straight after a reindex, where the day now points at a repaired passage
# that hiding would retire.

# Historical imports: setup:importPastBook (whole finished/abandoned book,
# dedupes on title+startedDay), setup:importCheckins (bulk, insert-if-absent,
# never clobbers app data), setup:createGhostUser (ex-members).
```

### Repairing a section plan

Both clients split the setup text only on newlines. A line such as
`Peter. 1-2, 11-12, … , 61-62` creates **one title**, not several assignments.
Expand the intended ranges explicitly and put them in reading order before
calling `expandBookSections`. Use `reorderBookRotation` separately to change
the reader order; changing a person's name in a title has no effect on who
is assigned.

1. Read the book, its indexed sections, associated poll setup, and section
   charges. Save the original records under `.context/` as private repair
   evidence. Resolve names to the book's existing reader IDs.
2. Preview with the exact current `expectedTitles` or `expectedRotation`.
   These guards catch concurrent changes. The helpers require an active book,
   consecutive sections matching its rotation, and no submissions, drafts,
   advanced deadlines, or section charges. A refusal means the history needs
   an explicit repair; do not clear writing or charges to bypass it.
3. Apply the inspected arguments with `dryRun:false`, then read back the
   book, all sections, and poll setup. Check IDs, titles, assignments, first
   deadline, and unchanged punishment/results. Expansion adds rows and keeps
   existing IDs; reordering keeps every row and changes assignments plus the
   book and saved setup rotations. Tests: `convex/sectionRepair.test.ts`.

These mutations send no announcements and update subscribed web/mobile
clients directly. No frontend release is needed to display corrected data.
Changing `books.rotation` alone is insufficient: sections store `assignedTo`,
and the poll retains its saved setup.

### September 2026 corrections (historical)

- After *The Odyssey* finished September 15, the old rollover charged two
  September 16 missed-day reports during the break. `clearBreakPenalties`
  removed those reports and four clouds after a preview; submitted reports,
  section charges, and the frozen book result were preserved. For another
  incident, inspect the actual break dates before choosing its bounded range.
- On September 29, *Theo of Golden* (`j57bs8yhn3vfnq328qtqks1shd8fb19j`) was
  expanded from five person-grouped titles to 31 ranges, `1–2` through `61–62`.
  Its rotation was then set to **Peter → Billy → Henry → Ian M → Ian S**,
  repeating, with the October 1 first deadline preserved. There were no
  submissions, drafts, or section charges at repair time. The helpers were
  committed as `e4b012b` and `1e7bae8`, tagged
  `backend-dev/20260929-210756` and `backend-dev/20260929-211212`. This records
  the repair, not the book's current progress; inspect live state before any
  further change.

## Account administration

**Signup does not claim an existing historical identity.** Live beta signup
uses `authCallbacks.createUser` and creates a new `users` row, then sets its
display name in the same transaction. A matching display name does not link
an account-less historical user. The October snapshot included six users but
only five credentials; the migration intentionally did not invent the sixth
login. Any future enrollment for that user must explicitly preserve their
existing user ID and history. Duplicate normalized usernames are rejected by
the password method (`USERNAME_TAKEN`).

**Auth beta uses the default `auth` component**, at `/auth`, with canonical
password accounts keyed by the app user ID. Usernames and password hashes
remain in `authUsername` and `authPasswordProvider`. Never mount beta over a
populated alpha `core/sessions` table. The migration completed October 21;
Ian confirmed successful re-login October 22. The durable record is
`migrations/2026-10-auth-beta/README.md`. One-time scripts/trials were archived
at `c8d1e00` (`archive/auth-beta-migration-2026-10`); do not rerun them on the
populated beta backend. Private backups/evidence stay in `.context/`.
Keep the old-client API adapters and genuine-alpha regression fixtures until
client compatibility is deliberately retired; those are not disposable tools.

**Token lifetimes are set in `convex/lib/auth.ts`**: access tokens last one
hour; the 30-day session window slides on activity. Beta retries a lost refresh
response until its successor is redeemed, subject to its outstanding-token
limit. Alpha refresh sessions are retired by the hard cutover. `api.auth`
preserves older phone contracts; `api.authBeta` serves updated clients. Both
use the same beta backend, existing signing keys and issuer. Members sign in
again with their existing credentials; old access JWTs expire naturally.

Deleting a `users` row does **not** delete its auth account. Identity repair
must keep `auth/accounts`, `authUsername/usernames` and
`authPasswordProvider/passwords` consistent and account for active sessions.
Do not apply historical `core`-only repair instructions to beta accounts.

Member-scoped queries need an identity (subject = users table id):

```sh
npx convex run clubs:home '{"clubId":"<club>"}' --identity '{"subject":"<usersId>"}'
```

## iMessage sync pipeline

Source of truth for pre-app history is the group chat "Push-up Club"
(chat #23 in the Messages DB).

1. Get a readable DB copy — macOS blocks `~/Library/Messages/chat.db` behind
   Full Disk Access, so have the user copy it to `tmp/chat.db`.
2. `node scripts/export-imessage.mjs --db tmp/chat.db --list` to find chats;
   `--chat 23 --out tmp/pushup-club.json` for the full export (handles
   `attributedBody` blobs and BigInt dates).
3. Parse: check-ins are short bare-emoji messages (⭐/🌟 star, ⛈ storm);
   exclude tapbacks (`Liked "…"`, `Loved "…"`, …); convert each to the
   sender's local day. Books kick off with plan messages (page allocations
   per person) and end with "Final Tally" messages (official clouds per
   member — authoritative over ledger math).
4. Import: `python3 scripts/import-history.py <clubId>` runs the archive from
   `.context/books-merged.json` + `tmp/checkins.json` (era sources:
   `.context/books-era{1..4}.json`). All idempotent.

**Day-attribution caveat**: members sometimes report just after midnight, so
a 1am ET message lands on the "wrong" local day. When the user corrects you
("X didn't star Tuesday"), fix with `backfillCheckin` — it replaces.

## Gotchas

- `npx convex data <table> --order desc` sorts by *creation time*, not by
  domain day fields — bulk imports bury older app-created rows deep in the
  listing. Don't conclude a row is absent from a truncated listing.
- The hourly cron only bills missed pushups from each member's join day
  (`memberships._creationTime`); pre-app silence is intentionally not billed
  (the official book tallies already embodied it).
- After data changes, sanity-check with `clubs:home` (today's statuses, book
  clouds) and `books:detail` (standings, current section, daysLate).
- Backend deploy: `npx convex dev --once`. Typecheck both configs:
  `npm run typecheck`.

## Verifying against a throwaway deployment

The club's data is real, so exercise anything that writes somewhere else
first. A local backend is the cheapest option (`npx convex deployment create`
gets you a throwaway cloud one if you need a URL):

```sh
cp .env.local /tmp/env.local.backup   # the CLI rewrites it, --env-file or not
npx convex dev --once --configure=existing   --team ianmacartney --project book-club-c4bab --dev-deployment local
```

The push then fails on `AUTH_JWKS, AUTH_PRIVATE_KEY` — `convex.config.ts`
mounts the auth component, which declares them required. Copy them over
rather than minting new ones:

```sh
for k in AUTH_JWKS AUTH_PRIVATE_KEY; do
  npx convex env set "$k" "$(npx convex env get "$k" --deployment secret-barracuda-975)"     --deployment local
done
```

Seed with a scratch `internalMutation` (`ctx.db.insert` straight into `users`
/ `clubs` / `memberships`, then `startBookHelper`) and drive it with
`npx convex run … --identity '{"subject":"<usersId>"}'`. Push sends log
`No push token found` per member — harmless, `sendBatch` swallows it.
Afterwards: delete the scratch file, `rm -rf .convex/local`, restore
`.env.local`, and `git checkout convex/_generated/api.d.ts` (codegen will have
added the scratch module to it).
