# Releasing

The live app is whatever is on `main`: every push to `main` that passes CI is deployed to GitHub Pages. A **release** is a version number, a changelog entry and a GitHub release that mark a point on `main`. Version numbers follow semantic versioning loosely: a minor version per finished milestone, a patch for follow-up fixes.

## 1. The release pull request

When the work for a release has been merged:

1. Branch from an up-to-date `main`, e.g. `release/1.22.0`.
2. Bump the version without creating a tag:

   ```bash
   npm version 1.22.0 --no-git-tag-version
   ```

   This updates `package.json` and `package-lock.json`.
3. Add the entry at the top of `CHANGELOG.md`, which follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/):

   ```markdown
   ## [1.22.0] - 2026-10-24

   One line on what this release is about (usually the milestone).

   ### Added
   - **Headline feature:** what it does for the user ([#123](https://github.com/ch-bas/threejs-sims-house-builder/issues/123))

   ### Changed
   - …

   ### Fixed
   - …
   ```

   Write for people using the app: what they'll notice, not how it was done. Link the issues. An `### Internal` section is fine for developer-facing changes.
   Move what has collected under `## [Unreleased]` into the new entry, and leave the empty `## [Unreleased]` heading at the top.
4. The release pull request is just that: the version bump in `package.json` and `package-lock.json`, and the `CHANGELOG.md` entry. Documentation for the features in it lands with the features: the README, [docs/architecture.md](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/docs/architecture.md) and [docs/design-notes.md](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/docs/design-notes.md) in their own pull requests, and this wiki (a separate repository) when the release is out.
5. Commit (`Release 1.22.0: bump version, lockfile, and changelog`), push, and open the pull request. CI must pass as for any change; see [[Development and testing|Development-and-testing]].

## 2. Merge: the deploy and the release

Everything runs in one workflow, `.github/workflows/ci.yml`. On a push to `main` (the merge of any pull request, release or not) it has three jobs:

1. **`test`**: the same gates as on a pull request: `npm ci`, `npm audit` (production dependencies, high and critical advisories), typecheck, lint with no warnings, the unit tests, the GitHub Pages build (`GITHUB_PAGES=true`, so the site is served under `/threejs-sims-house-builder/`) and the Content-Security-Policy step. It uploads `out/` as the Pages artifact.
2. **`deploy`** runs only after `test` passes, and only if that commit is still the head of `main`. Each commit on `main` gets its own run, so an older commit's slower run can finish after a newer one's; it then skips its deploy, and the site never steps back to an older build. A deploy in progress is never cancelled; a newer one waits for it.
3. **`release`** also runs only after `test` passes. It compares the version in `package.json` with the previous commit's. If the version changed and there's no GitHub release `v<version>` yet, it creates one, tagged `v<version>` on that very commit, with notes generated from the merged pull requests. Pushes that don't change the version create nothing, so a later merge can never carry the tag.

If the release commit fails the gate, land the fix, then run the workflow by hand on `main` (**Actions → CI → Run workflow**): a manual run releases from the commit it runs on.

## 3. Afterwards

- Check the [releases page](https://github.com/ch-bas/threejs-sims-house-builder/releases) for the new release and its notes.
- Open the [live app](https://ch-bas.github.io/threejs-sims-house-builder/) and do a quick smoke test: it loads, a saved house reopens, 3D and 2D both draw. Browsers holding the previous version's HTML may hit a missing chunk once; the app reloads itself once to pick up the new build.
- Close the milestone if the release finished one.
- Update this wiki: the version on [[Home|Home]], and the pages for what changed.

## Notes

- All workflow actions are pinned to commit SHAs.
- Dependabot (`.github/dependabot.yml`) opens one grouped pull request a week for minor and patch npm updates. Major upgrades of React, Next.js and Tailwind are held back on purpose. It also checks the workflow actions weekly.
- Don't push a `v*` tag for a version that hasn't been merged to `main`. The release job only ever runs on `main`; a tag already pushed by hand for the bumped version is used as it is.
