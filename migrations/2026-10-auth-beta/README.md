# Auth beta migration — completed October 21, 2026

The club's live personal **dev** deployment is `secret-barracuda-975`.
The unrelated default production deployment is `descriptive-bullfrog-96`.
The October cutover is complete; these notes are a historical record, not a
migration to run again.

On **October 22, Ian confirmed that he was prompted to log in again and that
signing in worked**. The prompt was expected because alpha refresh sessions
were retired. This supplies the real-member login confirmation that was still
missing from the automated release report; it does not establish that every
member or every device has tested the new release.

## Current auth and compatibility

- Web, mobile and backend pin `@convex-dev/auth@2.0.0-beta.0`.
- The backend mounts the package's default component name **`auth`** at `/auth`.
  Legacy `core` was unmounted. `api.authBeta` is a public function module,
  not a component name or a second session store.
- `authPasswordProvider` and `authUsername` retain their original mount names
  and data. Canonical password accounts use the app user ID as
  `providerAccountId`. Passwords, user IDs and club history were preserved.
- Updated clients use `api.authBeta`. `api.auth` preserves mutation kinds and
  the older result envelopes for installed phone bundles. Both use beta
  sessions. Keep these adapters until old clients are demonstrably retired;
  completing the data migration or publishing an OTA is not sufficient.
- Keep the issuer, signing keys, `/auth` JWKS URL, deployment URL and mobile
  SecureStore adapter stable. Access tokens last one hour; old access JWTs
  remained valid until expiry even though old refresh tokens were rejected.
- The `@convex-dev/auth-legacy` development dependency remains necessary for
  `convex/auth.test.ts`, which creates genuine alpha fixtures. It is not a
  mounted live backend. The legacy `users.createUser` callback also serves
  those fixtures; live beta signup uses `authCallbacks.createUser`.

`convex/lib/auth.ts` retains a password-verified account fallback for identities
missing a beta account (including signups racing the original snapshot).
It returns the existing app user ID through an internal callback only after
password verification; it does not claim an account by display name. Do not
remove or generalize that path as incidental documentation cleanup.

Signup calls the pinned library's registered mutation `_handler`, then sets the
initial display name to the username in the same transaction. `_handler` is
not a public typed library API. Before another auth upgrade, inspect the new
package implementation and rerun signup, password, session and old-client tests.

## What the migration did and proved

An intermediate deployment kept alpha login active while adding an empty beta
`auth` component. A fresh snapshot supplied **five canonical account records**,
imported with their original IDs into `auth/accounts`. Password and username
stores stayed in place; no live app-data restore was performed. The final
deployment unmounted `core` and served both client API formats through beta.

The final live export matched all **9,455 application documents across 19
tables**, six users, six memberships, five password records, five username
records and five canonical accounts. All **21 push component tables** matched
as well. Hosting assets changed through normal publication. No synthetic users
or other test data were created on the live deployment. The sixth user's lack
of credentials predated the migration; it did not manufacture a login for an
account-less historical member.

At release, 105 backend tests and 14 migration-tool tests passed, along with
root typechecks, ESLint, web build and full mobile preflight including an
isolated EAS-like export. The snapshot rehearsal used an alpha-created canary
to verify the original password, signed JWT, same user ID/membership/history,
old refresh rejection, wrong-password rejection, unauthenticated data denial,
both React clients, reload and sign-out. Live checks covered both refresh
formats, JWKS, unauthenticated data denial and the hosted login form.
Real member passwords were never requested or guessed during automated checks.

## Release references

The October cutover's website and iOS OTA shipped commit
`9f738ba814e9861efe2e45ece1095a35528609f6`:

- Website: https://secret-barracuda-975.convex.site
- Pushed web tag: `web-dev/20261021-234649`.
- Pushed mobile tag: `mobile-ota/20261021-234724`.
- iOS runtime `1.0.0`, EAS branch/environment `production`.
- [EAS update group](https://expo.dev/accounts/ianatconvex/projects/push-up-club/updates/15f35ed7-04bc-4364-be1b-1c9ea1014705).

The password-only upgrade required no new native binary, password reset or
reinstallation. That does not extend a TestFlight build's expiration; see
[mobile distribution notes](../../mobile/DISTRIBUTION.md) for that separate issue.

## Passkeys and recovery: deferred work

Ian chose **Face ID / Touch ID passkeys** as the preferred next login improvement.
Passkeys, verified recovery email and SMS were **not** enabled for live members.
The existing backend exposes authenticated password changes, but the current
web/mobile settings have no password-change or forgotten-password flow.

The October investigation of pinned **beta.0** found that its stock add-passkey
flow required an existing passkey, so enrolling the first key for a password-only
member needed a separate, reauthenticated linking flow. Do not create another
club user or link identities merely because their usernames match. Decide the
final relying-party domain first. The disposable web lab used separate password
and passkey identities; its domain-bound credentials cannot log into the live
club. A virtual authenticator passed registration/login tests; real Face ID,
iCloud/password-manager behavior and native iOS enrollment remain unverified.
Native iOS integration also needs associated domains/AASA and a new binary.
Recheck these findings against package source before implementing a future bump.

The recorded recovery proposal was to attach a verified email to the existing
identity after reauthentication, then test sender delivery and the iPhone
mail-to-browser handoff. The beta.0 investigation found no stock email-code or
SMS method. Email codes were an optional follow-up; SMS was deferred because
of delivery/provider overhead and phone-number recovery risks.

## Archive and recovery

On November 5, the completed trial apps, staging generators, snapshot import
scripts and their one-time tests were removed from the active tree. They remain
in commit **`c8d1e00`** and the local archive branch
**`archive/auth-beta-migration-2026-10`**. Recover individual files with, for example:

```sh
git show c8d1e00:migrations/2026-10-auth-beta/tools/prepare-account-import.py
```

The original trial deployments were provisioned to expire: `secret-basilisk-411`
and `formal-retriever-763` after 14 days from October 20, `brazen-dinosaur-366`
after one day, and `hip-goldfinch-419` after seven days from October 21.
Those scheduled expiry dates have passed; their remote state was not checked
as part of this documentation cleanup. Provision a new isolated backend for
future trials, without the club's crons, push component or live signing keys.

Private backups and evidence remain locally under `.context/live-auth-cutover/`:
`preflight-backup.zip` and `staged-backup.zip` include file storage;
`final-live-export.zip` and the JSON verification reports record the results.
Private snapshot data is not in Git or the archive branch. Original user-supplied
exports and local recovery artifacts were retained during cleanup.

Prefer fixing forward. A backend rollback must continue serving both client
contracts and preserve beta account/session data once beta clients have shipped.
An alpha-only backend would strand updated clients. Client-only rollback can
use the compatible `api.auth` endpoints without rolling back data. Never restore
an old full snapshot over newer club activity, notification state or hosting.
The early rehearsal ZIPs deliberately omit push/hosting state and are not live
restore images. Archived import tools are historical, not safe rerun commands
for the now-populated beta component.
