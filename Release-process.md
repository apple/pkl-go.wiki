## Pre-release
1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`, submit PR and merge.

## Release
1. Change version in `docs/antora.yml`
1. Change version in `VERSION.txt`
1. Commit and create a tag. Make sure the tag has a "v" prefix.
   ```
   git commit -m "Prepare <version> release"
   git tag -a v<VERSION> -m "Release version <VERSION>"
   ```
1. Push to upstream
   ```
   git push origin refs/tags/vx.x.x
   ```
1. Wait for CI build to complete
1. Create or merge into release branch
    - If new minor version:
       - `git checkout -b release/x.x`
       - push to origin
    - If patch release:
       - `git checkout release/x.x`
       - `git merge --ff-only main`
       - push to origin