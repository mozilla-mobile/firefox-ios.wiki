### Uplifting

With the current model being that development of features land on master, we need a way to uplift specific features into the release branch for the next release. To do this using git,

1. Checkout master and find the merge commit for the feature you're interested in uplifting. `git log --oneline --decorate`

2. Find the commit hashes of the commit BEFORE the merge of your feature (this should be the last commit on that feature branch) and the last commit on master where you branched your feature branch from. Let's call these FH (feature head) and MB (master base).

Usually you can find the parent you want via `^2`. If your merge is, say, `1e57eac39b9488c3747a76dc63f8b0c58f74c007`, you can use `git log -r "1e57eac39b9488c3747a76dc63f8b0c58f74c007^2"` to see the feature branch parent.

3. Checkout the commit before the merge (`git checkout <FH>`). 

4. Rebase your features commits onto the release branch using the commit the feature branch was started on (MB). This looks like `git rebase --onto <release-branch-name> <MB>`

5. Checkout your release branch

6. Merge the rebased changes onto your release branch `git merge --no-ff master`

7. Enter a descriptive merge commit name for the feature that was uplifted

That's it! You should now have the commits that consist of your feature branch overlaid on top of your release branch.