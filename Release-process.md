## Release
1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`
2. Change version in `docs/antora.yml`
3. Change version in `VERSION.txt`
4. Commit and create a tag. Make sure the tag has a "v" prefix.
   ```
   git commit -m "Prepare <version> release"
   git tag -a v<VERSION> -m "Release version <VERSION>"
   ```
6. Push to upstream
   ```
   git push --follow-tags
   ```

## Post release (after CI build completes)
1. Bump minor version in:
   * `docs/antora.yml`
   * `VERSION.txt`
2. Add a new section to release notes
3. Commit and push to upstream:
   ```
   git commit -m "Start next dev iteration"
   git push
   ```