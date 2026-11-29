# Contributing

Thanks for contributing to `dsh-model-reasoning`. This is a small external
plugin, but it is **published to npm and distributed to users** — so releases
must be coherent: a version bump without its documentation is a defect.

## Development

Prerequisites: Node.js ^22.18.0 || >=24.11.0 (the floor `tsdown`, this package's
bundler, declares), [pnpm](https://pnpm.io).

```sh
pnpm install      # installs build deps (tsdown, react, typescript)
pnpm typecheck    # tsc --noEmit (needs the local @deepseek-ai symlinks — see the plugin-development skill §5; ⚠️ npm install prunes them, re-create after any install)
pnpm bundle       # emits lib/index.js + lib/client.js
```

- `src/client/` is the browser plugin (slot registration, settings page, styles, locales).
- The client bundle keeps `@deepseek-ai/*` + `react` external (resolved from the
  loader's module table at runtime); everything else is inlined.
- UI must stay aligned with DSH: use `@deepseek-ai/dsh-client-ui-primitives`
  components (`Button`, `Menu`, `Pill`, `Input`, …) and `--dsw-alias-*` tokens.
- Copy is bilingual: add/keep both `en` and `zh` entries in `locales.ts`.

## What every release must contain

A release is ONE coherent change — code and its documentation land together.
Splitting a feature's docs into a later "docs release" is a defect. Every release
MUST include, in the SAME release:

1. **Code change** — implemented; `pnpm test` (typecheck + unit tests) passes and `pnpm bundle` succeeds (`lib/` produced).
2. **README.md (English)** — describes the new user-visible behavior, including any compatibility boundary the change moves (supported dsh floor; the release to use on older dsh).
3. **README.zh.md (Chinese)** — mirrors the same sections (same `##` section
   set; the release gate verifies the section counts match).
4. **CHANGELOG.md** — an entry under `## [<version>]` for this release, as the
   latest released entry (Keep a Changelog + SemVer).
5. **Version** — `package.json` version equals the CHANGELOG entry and the git
   tag `v<version>` on HEAD.
6. **Git** — working tree clean (everything committed), tag pushed.
7. **Not re-published** — the version must not already exist on npm.
8. **Semantic sweep (before tagging)** — the gate checks structure only. Re-read
   every sentence the change could have invalidated (README en/zh, compatibility
   statements and the supported-dsh floor, CHANGELOG wording) against the code,
   then run the standing self-check:「我这次改的东西，有没有哪句话、哪个字段的说法现在已经不对了？」
   Discipline source: `~/.agents/skills/dsh-plugin-development/SKILL.md` (§6).

## Verification — the release gate

The gate is **automated and blocking**: `scripts/release-check.mjs` checks every
item above and exits non-zero if any is missing. It runs:

- standalone: `pnpm release:check`,
- before packing: `prepack` (closes the `npm pack` + publish-tarball route), and
- **automatically before publish**: `prepublishOnly` runs it first, so
  `npm publish` **cannot proceed until every item passes** ("缺一不可").

It verifies: bilingual READMEs exist with matching section/subsection counts,
CHANGELOG has a non-empty current-version entry as the latest, version matches
the `v<version>` tag on HEAD, working tree is clean, `lib/` is built and fresh
(no `src/` file newer than the output), and the version is not already on npm.

**Known limitations (documented):**

- **`npm publish --ignore-scripts` bypasses the gate AND the post-publish
  verification.** This is an explicit user override of all lifecycle scripts;
  it cannot be prevented mechanically. Treat any release published that way as
  violating the process.
- **Content parity within sections is not mechanically verifiable.** The gate
  checks structural parity (section/subsection counts); translated wording must
  still be reviewed by hand.
- **Offline runs cannot confirm "not re-published".** A probe that cannot
  determine the answer (transport failure, timeout, unexpected HTTP status)
  BLOCKS the release after three bounded attempts;
  `DSH_RELEASE_ALLOW_REGISTRY_UNREACHABLE=1` is the deliberate override.
- **`postpublish` verifies after the fact, it cannot prevent.** It runs only
  after the package is already on npm; a finding there means the release is
  live but inconsistent — never re-publish the same version to "fix" it. It
  polls the registry for index eventual consistency (100 attempts, 3s apart;
  `DSH_POSTPUBLISH_ATTEMPTS` / `DSH_POSTPUBLISH_INTERVAL_MS` override) before
  judging, so a successful publish is not falsely flagged right after upload.

## Release steps

```sh
# 1. Make the change and its docs together:
#    code + README.md + README.zh.md + CHANGELOG entry, in one working tree.

# 2. Bump the version, commit, tag, push:
git add -A
git commit -m "chore: bump to <version>"
git tag v<version>
git push origin main
git push origin v<version>

# 3. The gate must pass (it also runs inside prepack/prepublishOnly):
pnpm release:check

# 4. Publish (npm auth + OTP):
npm publish

# 5. postpublish verifies automatically (dist-tags.latest + tarball contents).
#    A manual check is only needed if you published with --ignore-scripts:
npm view dsh-model-reasoning dist-tags   # latest must equal <version>
```

If `npm publish` is ever attempted with a missing item, the gate fails loudly
and the publish aborts — fix the item, then release the NEW version.

## Versioning

- Follow [SemVer](https://semver.org/spec/v2.0.0.html).
- Bug fixes → patch (`0.1.x`), features → minor (`0.2.0`).
- The `latest` npm tag follows the highest released version.

## Reporting issues

Open an issue at <https://github.com/karoc/dsh-model-reasoning/issues>.

## Publish verification contract (2026-11-01)

`npm publish` forwards lifecycle-hook exit codes: a nonzero `postpublish` makes a
**landed** upload look failed. Therefore:

- `postpublish` runs `node scripts/post-publish-check.mjs --advisory`: it reports
  the verdict (`CONFIRMED` / `PENDING_PROPAGATION` / `UNVERIFIED` /
  `CONTENT_MISMATCH` / `NOT_PUBLISHED`) but always exits 0.
- `npm run verify:publish` is the strict gate (`--strict`; PENDING exits 3).
- Preferred release path: `npm run publish:release` — gates, builds once, packs,
  verifies the packed bytes (sha512 + `files` whitelist → `.verify/pack.json`),
  publishes the tarball (npm runs no lifecycle scripts for a tarball argument),
  then verifies advisory.
- The check now waits **up to 10 minutes** for the registry to serve the new
  version (npm answers 202 Accepted and indexes asynchronously; the old ~60s
  window made successful publishes look ambiguous — 2026-11-29, 0.2.15 and
  0.3.1 were both live when the check had already given up). It polls the
  version document **every 20 seconds** (`DSH_POSTPUBLISH_INTERVAL_MS`): 30
  probes across the budget, so a version is noticed within 20s without
  hammering the registry. `--wait <minutes>` overrides the budget,
  `DSH_POSTPUBLISH_PROGRESS_MS` controls progress cadence.
- If it ends with `PENDING_PROPAGATION`: the upload was accepted but is not
  served yet. Do **not** re-publish at that point. Re-run
  `npm run verify:publish -- --wait 30` later; if the version is still absent
  after several hours, publish again — a duplicate upload fails with
  `EPUBLISHCONFLICT`, which proves the first one landed.
- Env seams: `DSH_POSTPUBLISH_{ATTEMPTS,INTERVAL_MS,TARBALL_ATTEMPTS,TARBALL_INTERVAL_MS,TARBALL_TIMEOUT_MS,BUDGET_MS,PROGRESS_MS}`,
  `DSH_POSTPUBLISH_ALLOW_CROSS_ORIGIN_TARBALL=1` for CDN-fronted mirrors.
