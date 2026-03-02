## Minor version releases

1. Add release notes to `docs/modules/ROOT/pages/CHANGELOG.adoc`, submit PR and merge into main.
1. Switch to main and update branch
    * `git checkout main`
    * `git pull upstream main`
1. Create a release branch
    * `git checkout -b release/x.x`
    * `git push upstream release/x.x`
1. Commit and create a tag. Make sure the first tag has a "v" prefix.
   ```
   git tag -a v<VERSION> -m "Release version <VERSION>"
   git tag -a pkl.golang@<VERSION> -m "Release of <VERSION> Pkl package"
   ```
1. Push to upstream
   ```
   git push upstream refs/tags/vx.x.x refs/tags/pkl.golang@x.x.x
   ```
1. Wait for CI build to complete
1. Prepare PR to start next dev iteration
    * docs/antora.yml: change version (no `v` prefix)
    * VERSION.txt: change version (no `v` prefix)
    * Commit `Start next dev iteration`, submit PR and merge after approval

## Patch version release

1. Pre-conditions: all commits are cherry-picked from `main` branch, committed, and CI is green.
1. From branch `release/x.x`: submit a PR
    * In a separate commit, update docs/antora.yml and VERSION.txt (both with no `v` prefix)
    * In one commit, update CHANGELOG.adoc
    * Submit PR to release/x.x branch and rebase merge
1. Commit and create a tag. Make sure the tag has a "v" prefix.
   ```
   git tag -a v<VERSION> -m "Release version <VERSION>"
   git tag -a pkl.golang@<VERSION> -m "Release of <VERSION> Pkl package"
   ```
1. Push to upstream
   ```
   git push upstream refs/tags/vx.x.x refs/tags/pkl.golang@x.x.x
   ```
1. Wait for CI build to complete
1. Cherry-pick release notes
    1. Create branch and cherry pick
        ```
        git checkout -b cherry-pick-release-notes main
        git cherry-pick $(git rev-parse release/x.x)
        ```
    2. Submit PR to main branch and merge
