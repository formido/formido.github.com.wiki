##### Squash a feature branch #####
Switch to the master branch and make sure you are up to date.
```
git checkout [mainline branch]
git fetch 
git pull
git merge [feature branch]
```
Reset the master branch to origin's state.
```
git reset origin/[remote mainline branch]
```
Git now considers all changes as unstaged changes. We can add these changes as one commit. Adding `.` will also add untracked files.
```
git add --all
git commit
```

##### Fix anything #####

    git reflog

...sample output:

    95ffd76 HEAD@{1}: merge refactor-monitor-reports-wip: Fast-forward
    bf0e1cd HEAD@{2}: checkout: moving from refactor-monitor-reports-wip to dev

...then:

    git reset --hard HEAD@{2}

##### Revert a single file #####

    git checkout [filename]

##### Stage part of a file #####

    git add --patch [filename]

It's easy to go through hunk by hunk, and if git guesses wrong, you can split the hunks with `s`. Hitting `?` during the process shows all the one letter commands.

##### Archive branches #####

    git tag archive/[branch name] [branch name]
    git branch -d [branch name]
    git push origin :[branch name]
    git push --tags