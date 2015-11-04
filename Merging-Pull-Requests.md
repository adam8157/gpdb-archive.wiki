Avoiding introducing non-linear Merge Commits:

**Heikki's email (@hlinnaka)**

To be clear though: please try to avoid introducing merge commits like this! Always rebase your patches over current master before pushing. I never do "git pull" myself, I always use "git pull --rebase", which avoids merge commits.

Also, before pushing, always do "git push --dry-run" first. It will print out something like:

To git@github.com:hlinnaka/gpdb.git
   f902442..348f3e8  master -> master

Copy-paste the commit ids, and have one last look at what you're about to push:

git log f902442..348f3e8

Check that there are no merge commits. You can also do -p or --stat to show more details of what you're about to push.

**Follow on note from Daniel Gustafsson(danielgustafsson) to change the default *git pull* operation:**

This can also be set as the default by adding "rebase = true” under the [pull]
section of .gitconfig.