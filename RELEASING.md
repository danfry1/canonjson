# Releasing canonjson

A version tag publishes the package from CI through npm trusted publishing. No npm
token exists, and nothing is installable until a maintainer approves it with 2FA.

## Before tagging

1. Set `version` in `package.json`.
2. Merge that to `main` through a pull request and wait for CI on `main` to pass.

## Tag

On the merge commit on `main`:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
```

`.github/workflows/release.yml` then:

- checks the tag matches `package.json`;
- runs the format, lint, type and test checks, builds, and checks the package;
- stages the package on npm with provenance, unless that version is already
  published;
- creates the GitHub release with generated notes.

## Approve the staged version

```sh
npm stage list canonjson
npm stage download <id>    # inspect what will ship
npm stage approve <id>     # asks for 2FA
```

The **Staged Packages** tab on npmjs.com does the same.

## Check the release

```sh
npm view canonjson dist-tags versions --json
npm install canonjson@X.Y.Z && npm audit signatures    # in an empty project
```

Releases are immutable: once published, the tag and its files cannot change. Fix a
bad release with a new patch version.
