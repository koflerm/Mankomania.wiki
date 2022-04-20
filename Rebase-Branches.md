$ cd /my/repo
$ git checkout my-feature-branch
$ git fetch
$ git rebase origin/master -i          # 1
$ git push -f origin/my-feature-branch # 2