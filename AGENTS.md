# AGENTS.md

## Trying unreleased changes in an app

Apps install our gems from GitHub Packages only, never from a branch or commit of their repository (`github:` or `git:` in the Gemfile), so their CI, previews and Heroku builds need no access to the gem repositories. To try a change in an app before releasing it:

1. Push the branch and run the "Publish pre-release" workflow on it: `gh workflow run publish-prerelease.yml --ref <branch>`. A branch from before the workflow was added needs the default branch merged in first.
2. The run reports the version in its summary and as a notice in `gh run view <run-id>`, e.g. `1.2.1.pre.mybranch.1a2b3c4`: a pre-release of the next patch version. Pin it in the app's Gemfile, inside the `source "https://rubygems.pkg.github.com/denkungsart"` block, and run `bundle update <gem> --conservative`.
3. Publish a new pre-release for each change you want to try. Release the gem and pin the released version before the app's pull request is merged.
