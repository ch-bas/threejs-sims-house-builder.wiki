# Releasing

The live app is whatever is on `main`: every push to `main` is built and deployed to GitHub Pages. A **release** is a version number, a changelog entry and a GitHub release that mark a point on `main`. Version numbers follow semantic versioning loosely: a minor version per finished milestone, a patch for follow-up fixes.

## 1. The release pull request

When the work for a release has been merged:

1. Branch from an up-to-date `main`, e.g. `release/1.21.0`.
2. Bump the version without creating a tag:

   ```bash
   npm version 1.21.0 --no-git-tag-version
   ```

   This updates `package.json` and `package-lock.json`.
3. Add the entry at the top of `CHANGELOG.md`, which follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/):

   ```markdown
   ## [1.21.0] - 2026-11-02

   One line on what this release is about (usually the milestone).

   ### Added
   - **Headline feature:** what it does for the user ([#123](https://github.com/ch-bas/threejs-sims-house-builder/issues/123))

   ### Changed
   - …

   ### Fixed
   - …
   ```

   Write for people using the app: what they'll notice, not how it was done. Link the issues. An `### Internal` section is fine for developer-facing changes.
4. If the release changes what the app does, update the README (Feature tour, Keyboard shortcuts, Module layout, Design notes) and this wiki to match.
5. Commit (`Release 1.21.0: bump version, lockfile, and changelog`), push, and open the pull request. CI must pass as for any change; see [[Development and testing|Development-and-testing]].

## 2. Merge: the release and the deploy

Merging the release PR to `main` starts two workflows:

- **Release** (`.github/workflows/release.yml`) reads the version from `package.json`. If there's no GitHub release `v<version>` yet, it creates one, tagged `v<version>` on the pushed commit, with notes generated from the merged pull requests. Pushes that don't change the version find the release already there and do nothing. Runs are serialised so two quick pushes can't race to create the same release.
- **Deploy to GitHub Pages** (`.github/workflows/deploy-room-organizer.yml`) repeats the CI gates (typecheck, lint, tests), builds with `GITHUB_PAGES=true` so the site is served under `/threejs-sims-house-builder/`, uploads `out/` and deploys it. This runs on every push to `main`, release or not.

## 3. Afterwards

- Check the [releases page](https://github.com/ch-bas/threejs-sims-house-builder/releases) for the new release and its notes.
- Open the [live app](https://ch-bas.github.io/threejs-sims-house-builder/) and do a quick smoke test: it loads, a saved house reopens, 3D and 2D both draw. Browsers holding the previous version's HTML may hit a missing chunk once; the app reloads itself once to pick up the new build.
- Close the milestone if the release finished one.

## Notes

- All workflow actions are pinned to commit SHAs.
- Dependabot (`.github/dependabot.yml`) opens one grouped pull request a week for minor and patch npm updates. Major upgrades of React, Next.js and Tailwind are held back on purpose.
- Don't push a `v*` tag for a version that hasn't been merged to `main`; the Release workflow only ever looks at what's on `main`.
