```
git filter-branch --commit-filter '
        if [ "$GIT_AUTHOR_NAME" = "<author old name>" ];`
        then`
                GIT_AUTHOR_NAME="<author name>";
                GIT_AUTHOR_EMAIL="<author email>";
                GIT_COMMITTER_NAME="<author name>";
                GIT_COMMITTER_EMAIL="<author email>";
                git commit-tree "$@";
        else
                git commit-tree "$@";
        fi' HEAD

        git filter-branch --tree-filter 'rm -f US.txt' HEAD
```
