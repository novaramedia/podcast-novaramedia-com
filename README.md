# podcast-novaramedia-com

sounds good

## Build System

This theme now uses the nm-stylus-library design system. To work with styles:

1. Install dependencies: `npm install`
2. Build CSS: `npm run build`
3. For development: `npm run watch`

The Stylus source files are in `src/styl/` and the compiled CSS is output to `dist/style.css`.

### plugin dependencies

- CMB2

## Releasing

`master` is the only long-lived branch. Merging to it does not change the live site; publishing a release does.

1. In a PR, set the new version in `style.css` and `package.json` (run `npm version <x.y.z> --no-git-tag-version` for the second), and rename `[Unreleased]` in `CHANGELOG.md` to the version and date.
2. Merge it, then publish a GitHub release on `master` with the tag `v<x.y.z>`.
3. The **Deploy to Production** workflow pulls that tag on the live server, clears the page cache, and checks the version, the homepage and the main feed.

To redeploy or roll back, run the same workflow from the Actions tab with the version tag you want.

### Deploy setup

The workflow uses a GitHub environment called `production`, limited to the `master` branch and `v*` tags, with these secrets: `KINSTA_SSH_KEY`, `KINSTA_SSH_KNOWN_HOSTS`, `KINSTA_SSH_HOST`, `KINSTA_SSH_PORT` and `KINSTA_SSH_USER`.

The live theme folder is a git checkout that the workflow resets on every deploy, so edits made directly on the server are lost.
