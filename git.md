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