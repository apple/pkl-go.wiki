## Release
1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`
2. Change version in `docs/antora.yml`
3. Change version in `VERSION.txt`
4. Commit and create a tag. Make sure the tag has a "v" prefix.
   ```
   git commit -m "Prepare <version> release"
   git tag -a v<VERSION> -m "Release version <VERSION>"
   ```
5. Push to upstream
   ```
   git push origin refs/tags/vx.x.x
   ```
6. Wait for CI build to complete
7. Create or merge into release branch
    - If new minor version:
       - `git checkout -b release/x.x`
       - push to origin
    - If patch release:
       - `git checkout release/x.x`
       - `git merge --ff-only main`
       - push to origin