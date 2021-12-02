## Naming the PR

The name of a PR is important, because it will eventually become the commit that shows up in `main`. Here are the guidelines for how to name a PR.

Anatomy of a PR: `Keyword` `#issue-number` `[version-number]` `Short summary`

Key Word | Meaning
--- | --
Add | Create a capability e.g. feature, test, dependency.
Cut | Remove a capability e.g. feature, test, dependency.
Fix | Fix an issue e.g. bug, typo, accident, misstatement.
Bump | Increase the version of something e.g. dependency.
Make | Change the build process, or tooling, or infra.
Refactor | A code change that is just refactoring.
Document | Refactor of documentation, e.g. help files.

## Merging the PR

Firefox-iOS uses a `Squash & Merge` policy which results in your entire PR being a single commit on the `main` commit history.