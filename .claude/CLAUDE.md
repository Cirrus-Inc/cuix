# cuix: local Claude Code rules

Shared accessible UI library (`@cirrus/cuix`), delivered by git tag. Global rules in
`~/.claude/CLAUDE.md` apply; this file holds only what is specific to this repo.

## Commands

- Install: `npm ci` (Node >= 22.18), then `npx playwright install chromium webkit` once.
- Playground: `npm run playground` on `localhost:5179` (`strictPort`).
- Gate: `npm run check` (typecheck, lint, contrast, the three gates, build, unit tests).
- E2E: `npm run e2e`. On a second checkout: `E2E_PORT=5189 npm run e2e`, since the
  harness reuses a server already on 5179 and would test the other checkout.
- Consumer smoke: `npm run smoke:consumer`.
- Release (maintainers, from clean up-to-date `main`): `npm run release -- X.Y.Z`.

CI runs `check`, `smoke:consumer` and `e2e` on every PR; `main` publishes the demo to Pages.

## Every PR carries

- A bullet under `[Unreleased]` in `CHANGELOG.md`; the release fails when there are none.
- The matching `docs/` file when a token, component contract or gate changes.
- Conventional Commits headers (`feat(react)`, `fix(tokens)`, `docs`).
- A minor release (`X.Y.0`) also needs the manual VoiceOver + NVDA pass over the
  playground; maintainers do it at release time (`release.sh` asks, it cannot check).

## Settled decisions

`ARCHITECTURE.md` D1-D23 are settled. Reopen one with a written case in an issue, never in
a PR. A new token or component needs a real use in at least two consumer apps.

## Gates

- Three gates: `check-ui-className.mjs`, `check-disabled-title.sh`,
  `check-nested-scrollers.sh`. The first also carries a per-file ratchet baseline that
  never rises; when a count falls, run `node scripts/check-ui-className.mjs
  --update-baseline` in the same PR.
- The scripts are vendored into consumers by `scripts/install-gates.sh`. A rule change
  belongs here, never in a copied script.
- No appearance utilities (`bg-*`, `text-*`, `rounded-*`, `p-*`...) in the `className`
  of a cuix primitive. Rules and escape hatches: `docs/gates.md`.
- A red gate is never bypassed; fix the cause.

## Release and `dist/`

- `dist/` is gitignored and exists only on the tag commit; it never lands on `main`.
- `scripts/release.sh` bumps the version and install snippets, runs the gate and smoke,
  folds `[Unreleased]`, commits `dist/` on a `release/` branch, tags, untracks `dist/`,
  pushes, opens the release PR and publishes the GitHub release.
- Consumers pin an exact tag: `npm i @cirrus/cuix@github:Cirrus-Inc/cuix#vX.Y.Z`.
  Nothing upgrades until the tag changes; a removed token stays as a deprecated alias
  for one minor.

## Ports

5179 is shared across checkouts (playground and e2e). Use `E2E_PORT=5189` on the second.
