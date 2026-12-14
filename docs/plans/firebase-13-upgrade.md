# Firebase 13 upgrade: hold before merge

Status: branch `chore/firebase-13` is pushed but not merged or released.

## What changed

- `firebase` `^12.19.0` -> `^13.5.0` (client SDK, bundled into the site).
- `@firebase/rules-unit-testing` `^5.0.2` -> `^6.0.0` (dev; its peer is firebase 13).
- No source, rules, workflow, Firebase project config or data-format changes.

Audit: the `@grpc/grpc-js` high advisory is gone. Master had 4 high findings;
the branch has 1 high (`tar`, dev tooling via firebase-tools) and 15 moderate.

## Verified locally

- `npm run build`, `npm test` (exit 0), all `test:*-ui` scripts (exit 0),
  `test:sw-navigation` (exit 0), `test:rules` on Java 25 with the emulator (exit 0).
- `release:build`, `release:verify`, `test:starter-ui`, `check-deploy-artifact`,
  `installable.mjs` for the production and rehearsal builds (all exit 0).
- Headless `omarchy agent look page` on the built app (`/ls9-flashcards-site/`):
  welcome screen renders, no console errors.

## Not verified (why this is held)

- Real Google sign-in and production Firestore sync with the upgraded SDK. The
  emulator tests cover sync logic and rules, but not the real Auth provider or
  the production backend.
- Behaviour on an installed device (PWA) after the SDK change.
- Upstream 13.0.0 breaking changes touch AI Logic and removed Vertex APIs, which
  this app does not import. Firestore 4.21 fixes listed in its changelog are
  patch-level. Auth is only a patch bump.

## Next steps

1. Deploy this branch's build to the test project only (`flashcards-ls9-auth-test`,
   rehearsal build) and sign in with a test account: sign-in, sync on two devices,
   sign-out, account deletion path.
2. If that passes, open the PR, wait for CI, and merge (publishes to production).
3. Re-run `npm audit` after merge to confirm the remaining `tar` high is dev-only,
   or track it separately.
