##### Squash a feature branch #####

http://makandracards.com/makandra/527-squash-several-git-commits-into-a-single-commit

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