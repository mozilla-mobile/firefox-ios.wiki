# Old page: Scheduled for deletion #

### Easy Uplifting  ✅

For patches which only contain one commit, simply running `git cherry-pick <commit>` from the release branch you want to uplift to will suffice. When uplifting PRs with many commits, Github's command line tool [hub](https://github.com/github/hub) makes this a breeze. While on the release branch, running:

`hub am <link to PR>`

You'll be able to overlay the PRs commits onto of the release branch you're interested in uplifting to.

### Advanced Uplifting  ⚠️

Interesting in uplifting without using `hub`? Continue onwards to learn more about transplanting commits and branches using git.

1. Check out master and find the merge commit for the feature you're interested in uplifting. Often a friendly developer will have posted this to the bug, but otherwise you can use `git log --oneline --decorate`.

    You should also check subsequent history to see if any follow-ups were landed, either as standalone commits or as merges. You must cherry-pick these, too!

2. You're going to *transplant* the feature work that landed onto the release branch, creating a new merge as if the work were done there.

    Find the commit hashes of the commit BEFORE the merge of your feature (this should be the last commit on that feature branch) and the last commit on master where you branched your feature branch from. Let's call these FH (feature head) and MB (master base).

    Usually you can find the parent you want via the [git caret operator `^2`](http://stackoverflow.com/questions/7211092/how-do-i-find-out-the-numbering-of-merge-commit-parents). If your merge is, say, `1e57eac39b9488c3747a76dc63f8b0c58f74c007`, you can use `git log -r "1e57eac39b9488c3747a76dc63f8b0c58f74c007^2"` to see the feature branch parent.

3. Check out the commit before the merge (`git checkout <FH>`). 

4. Rebase your feature's commits onto the release branch using the commit the feature branch was started on (MB). This looks like `git rebase --onto <release-branch-name> <MB>`

5. Check out your release branch. If this was the last branch you were on, you can use `git checkout -` to flip back and forth.

6. Merge the rebased changes onto your release branch. Typically those rebased changes were your previous head, so you can use `git merge --no-ff -m "Bug 1234567 - Fix frobnicator. r=reviewer (uplift)." -`.

7. If you didn't add `-m` to the merge command, enter a descriptive merge commit name for the feature that was uplifted. Include the bug number and the reviewer.

8. If there were any follow-up fixes merged, follow the same process for those (or cherry-pick them into your transplanted branch before merge). If there were any follow-up commits directly to master, you can use `git cherry-pick` to grab them now.

That's it! You should now have the commits that consist of your feature branch overlaid on top of your release branch.

You can push this to the release branch, without forcing.

The commands are summarized below.
```
git checkout <FH>
git rebase --onto <release-branch-name> <MB>
git checkout <release-branch-name>
git merge --no-ff -m "Bug 1234567 - Fix frobnicator. r=reviewer (uplift)." -
git log origin/<release-branch-name>.. # check
git push origin <release-branch-name>
```