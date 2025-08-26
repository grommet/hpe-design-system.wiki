This release flow largely follows the usual [release steps for grommet](https://github.com/grommet/grommet/wiki/Release) or grommet-theme-hpe, with some minor modifications.

## Pre-release

1. Open your local clone of hpe-design-system - make sure it is all cleaned up without any local changes on your master branch.
1. `git pull` - make sure you are up to date with the master branch.
1. `cd aries-site && yarn start` - make sure the expected design token changes are coming through on the HPE Design System docs.
   - If you want to test the CSS output you can test locally in `sandbox/native-web`:
      - First, run `yarn build` in `design-tokens/`.
      - Then, run `yarn dev` in `sandbox/native-web`.
1. `yarn changeset version` - This takes any [changesets](https://github.com/changesets/changesets) and:
   - Consolidates the changes into CHANGELOG.md
   - Bumps the hpe-design-tokens `package.json` version to the appropriate value based on the changesets.
1. `git checkout -b update-version` - Switch to a branch (e.g. update-version).
1. `git add . && git commit -m "Update version"` - Commit the changes.
1. `git push --set-upstream origin update-version` - Push the changes.
1. Create a PR and have one other developer review the CHANGELOG and version number change.
   - PR description: `yarn changeset version`
1. Merge the PR and :warning: check that ["Update design-tokens-stable" Github action](https://github.com/grommet/hpe-design-system/actions/workflows/update-design-tokens-stable.yml) passes before continuing.

## Github release

1. Return to `master` branch and `git pull`.
1. Create Github tag `git tag hpe-design-tokens@X.Y.Z`.
1. Push the tag to Github `git push origin hpe-design-tokens@X.Y.Z`
1. In Github, [draft a new release](https://github.com/grommet/hpe-design-system/releases).
1. Title the release `hpe-design-tokens@X.Y.Z`.
1. Paste the content for this release from [CHANGELOG.md](https://github.com/grommet/hpe-design-system/blob/master/design-tokens/CHANGELOG.md?plain=1) into the release notes.
1. Hit publish 👏 . (NOTE: This will only publish the release on Github. See next steps for publishing the NPM package).

## NPM release

NOTE: In future, it would be good to automate the NPM release step alongside the publishing of the Github release. However, for the time being, publishing the NPM package is a manual step.

1. Return to local clone of hpe-design-system.
1. `git checkout design-tokens-stable` - Go to the stable branch.
   - It can be helpful to have a separate clone that you leave checked out to this branch. You might need to delete some local folders/.gitignore/etc. Make sure the files you have on your local branch match those on `design-tokens-stable` since you'll be publishing directly from local.
1. `git pull` - Make sure you have the latest.
   - Inspect the `dist/` content to make sure the expected changes are coming through.
1. 🚀 Publish the package! `npm publish`

## Post release

1. Check that the [version has been registered by NPM](https://www.npmjs.com/package/hpe-design-tokens).
1. If this was a major or minor bump of hpe-design-tokens, do a grommet-theme-hpe release that bumps the dependency version for hpe-design-tokens.
   - Typically, a minor bump of hpe-design-tokens warrants a minor bump in grommet-theme-hpe and a major bump of hpe-design-tokens warrants a major bump in grommet-theme-hpe.
1. Post an announcement in #hpe-design-system.