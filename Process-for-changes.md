The following outlines how direct contributors should make changes to the repo. The goal is to retain a clean tree of changes, with each commit relating to a specific feature, fix or update.

Those without *write* permissions should first [fork](https://help.github.com/articles/fork-a-repo/) the repo and then apply the following.

## Always on a branch

No matter how small the change, all changes must be done on a branch and never directly to *master* (in fact *master* is protected so this shouldn't be possible!)

Clone the repo then create your new branch. Please use one of the following prefixes to help categorise the change being made;

- `feature` (you're adding new functionality to the overall project, or adding a new page)
- `fix` (you're fixing an issue that affects the overall project, or an issue with a page)
- `update` (you're making an update to the overall project, or an existing page)

For example `git checkout -b feature/wex-bo-business-continuity-page`.

## Start with a commit

Start your new branch with an empty commit.

```bash
git commit --allow-empty
```

This should contain a short title (50 chars or less) and then a description of the planned change. We encourage you to read [how to write a Git commit message](http://chris.beams.io/posts/git-commit/) before doing so.

## Let everyone know

Next push your branch.

```bash
git push -u origin feature/wex-bo-business-continuity-page
```

The intention is to create a PR right from the start so that your proposed change is visible to all. This means all other contributors can feedback if they see any issues, and give help and advice if relevant. Better that than a completed PR which has to be canned because of an issue you weren't aware of.

Once pushed you'll need to go to GitHub to actually create the PR. You'll see GitHub automatically takes your first empty commit and uses it to populate the pull request title and description. Nice! You should also assign yourself to the PR so everyone knows the work is with you.

## Now code

Now get on and code. You are advised to commit frequently and push often. Don't worry too much about your commit messages here. They will be used as part of the PR process so don't ignore them completely (e.g `WIP`, `Still WIP`, `More WIP!`) but also don't start writing mini novellas for each one unless its relevant.

You should also be keeping your branch up to date with *master*. Please use `rebase` to do this, not `merge`.

```bash
git rebase orign/master
```

Briefly a `rebase` applies your commits to the latest from *master*, a `merge` slots them in amongst the other commits. We found this https://github.com/ginatrapani/todo.txt-android/wiki/Using-git-rebase helpful in understanding how `rebase` works.

## Get it looked at

When you're finished and have pushed your last commit unassign yourself from the PR in GitHub and add a comment along the lines of _Please could someone :eyes: at this PR for me. Thx!_

Another collaborator should then come back to confirm they are doing the PR. The two of you will then work to confirm the changes are ok, at which point its time to prep for the merge.

## Prep for merge

To prep your branch for merging you'll need to `squash` your commits down to one. The simplest way to do this is with an interactive `rebase`. We've found the easiest way to go about this is to do the following.

```bash
git merge-base feature/wex-bo-business-continuity-page origin/master
e622687e3a3f5caf74f354209d646f52efae061f
git rebase -i e622687e3a3f5caf74f354209d646f52efae061f
```

A lot of examples of `rebase` will use something like `git rebase -i HEAD~4`, but this requires you working out how many commits you've made. As we want to squash all commits since we branched of *master* we've found the `merge-base` command the easiest way of figuring out what commit to go back to.

For details on squashing commits and using interactive `rebase` please read [Thoughbot's](https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history) post all about it.

In summary though you should be presented with something like this;

```
#pick 07c5abd Add new WEX BO business continuity page
pick de9b1eb Create a new file
pick 3e7ee36 Copy in template
pick fa20af3 Update to include content
```

The first will be your empty commit, and the rest everything you've done since. You'll want to set that to look like this;

```
pick 07c5abd Add new WEX BO business continuity page
s de9b1eb Create a new file
s 3e7ee36 Copy in template
s fa20af3 Update to include content
```

When you save and close this (using your git commit editor of choice) you'll then be shown all the commit messages listed above in the same order. Simply update the commit message to take account of anything you did differently from the original plan and then save.

Because we're rebasing we need to tell GitHub to discard what its got and instead use our new single commit `git push -f`.

## Final step - merging to develop

Once the commit has been pushed up all that remains is to double check the message with another collaborator (it can be the same as helped out on the PR) and then to click the *Merge* button in GitHub.

*Please* also ensure you delete your branch in GitHub afterwards (GitHub even provides the option right next to the body).