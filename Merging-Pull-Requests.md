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

**An example of doing linear merge of pull request (PR) from contributor**

Using PR#146 as an example:

    # Given 'origin' point to the github GPDB: 
    #    origin git@github.com:greenplum-db/gpdb.git (fetch)
    #    origin git@github.com:greenplum-db/gpdb.git (push)
    # make sure the local master is matching the latest remote
    git checkout master
    git pull --ff-only origin master
    
    # get the PR as a local branch
    git checkout -b andreasscherbaum-readme
    git pull git://github.com/andreasscherbaum/gpdb.git readme
    
    # rebase the PR to latest of master
    git checkout andreasscherbaum-readme
    git rebase master
    
    # forward only merge the local branch
    # if found merge conflict, comment in PR to solve the conflict, then restart.
    git checkout master
    git merge --ff-only andreasscherbaum-readme
    
    # dry-run a push, and make sure no merge conflict
    git push --dry-run origin master
    git log d775125..7f4e2b1
    
    # finally push the change back.
    git push origin master

At the end, you should see a linear commit history.

**An example of linear merge for committer**

    # try to pull latest from github, and resolve conflicts
    git checkout master
    git pull --rebase origin master
    
    # dry-run push the pending PR to remote
    git push --dry-run origin master
    
    # verify the dry-run
    git log <result from above>
    
    # finally push the change in.
    git push origin master