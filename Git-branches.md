So this is a concept in git I found a little harder to grok than in SVN, for whatever reason.  I have put here a session where I created a branch worked with it, merged someone's pull request, worked on another branch, resolved a conflict, and brought it all together into master, with the output, to remind myself of how the pointers are changed when one works with branches.  

I also like this model of using branches to do development, and am trying out that concept:  https://nvie.com/posts/a-successful-git-branching-model/

### making a feature branch, working with it, merging back to master

Here I make my new branch and switch to it.  Note how the asterisk changes below.  

```
(base) C:\Users\mmartini>conda activate mmfavs

(mmfavs) C:\Users\mmartini>cd c:\projects\python\ADCPy

(mmfavs) c:\projects\python\ADCPy>git branch --help

(mmfavs) c:\projects\python\ADCPy>git branch
* master

(mmfavs) c:\projects\python\ADCPy>git branch package-prep

(mmfavs) c:\projects\python\ADCPy>git branch
* master
  package-prep

(mmfavs) c:\projects\python\ADCPy>git checkout package-prep
Switched to branch 'package-prep'

(mmfavs) c:\projects\python\ADCPy>git branch
  master
* package-prep
```

So I've worked on my branch and I've made commits with 
```
git commit -a -m "the comment"
git push origin the_branch_name
```
And thus my local computer is always up to date because I did the work and pushed it to gethub.  Incidentally, origin is git's name for where the code was cloned from, branch master or whatever.

This can get pretty complicated with multiple branches.  To get the status of the branches, and what is linked to what: `git remote show origin`

Now someone else has helped me out, I've accepted and merged a pull request _to a branch_ on github, and I want to bring those changes down to my local machine.  Here is what the sequence looks like.  Watch package-prep go from out of date to up to date.

```
(pkgADCPy) c:\projects\python\ADCPy>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (local out of date)

(pkgADCPy) c:\projects\python\ADCPy>git pull origin package-prep:package-prep
From https://github.com/mmartini-usgs/ADCPy
   44e3d4c..8b2bf26  package-prep -> package-prep
warning: fetch updated the current branch head.
fast-forwarding your working tree from
commit 44e3d4c63d73c175942786aabb65e6910f32b125.
Already up to date.

(pkgADCPy) c:\projects\python\ADCPy>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (up to date)
```
After updating the changes from the pull-request on my local machine, I added some more comments to the file and needed to update github with those changes.  So that was another round of commit-push like so:
```
(pkgADCPy) c:\projects\python\ADCPy\docs>git commit -a -m "add some notes to remember travis fine points"
[package-prep b63fcde] add some notes to remember travis fine points
 1 file changed, 7 insertions(+)

(pkgADCPy) c:\projects\python\ADCPy\docs>git push origin package-prep
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 620 bytes | 620.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/mmartini-usgs/ADCPy
   8b2bf26..b63fcde  package-prep -> package-prep
```
finally, I'm satisfied, and want to merge back to the main work flow, e.g. master, and this is done from the perspective of the branch I am in.  In other words, one merges into the active branch.  So that needs to be master.
```
(pkgADCPy) c:\projects\python\ADCPy\docs>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (up to date)

(pkgADCPy) c:\projects\python\ADCPy\docs>git branch
  add-docs
  add-tests1
  master
* package-prep

(pkgADCPy) c:\projects\python\ADCPy\docs>git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

(pkgADCPy) c:\projects\python\ADCPy\docs>git branch
  add-docs
  add-tests1
* master
  package-prep
```
So I'm in the master branch, I will now merge the changes from my package-prep branch, here is what that looks like:
```
(pkgADCPy) c:\projects\python\ADCPy\docs>git merge package-prep
Updating 6c25b7d..b63fcde
Fast-forward
 .travis.yml                          |  51 ++++++++++++
 EPICstuff/ADCPcdf2ncEPIC.py          |   4 +-
 EPICstuff/__init__.py                |   1 +
 Nortekstuff/__init__.py              |   7 +-
 TRDIstuff/TRDIpd0tonetcdf.py         |   5 +-
 TRDIstuff/__init__.py                |   7 +-
 __init__.py                          |  10 +--
 requirements-dev.txt                 |   5 ++
 setup.py                             |  45 ++++-------
 tests/.gitattributes                 |   1 +
 tests/9991wh000.000                  |   3 +
 tests/test_TRDIpd0_analyzepd0file.py | 147 +++++++++++++++++++++++++++++++++++
 12 files changed, 236 insertions(+), 50 deletions(-)
 create mode 100644 .travis.yml
 create mode 100644 requirements-dev.txt
 create mode 100644 tests/.gitattributes
 create mode 100644 tests/9991wh000.000
 create mode 100644 tests/test_TRDIpd0_analyzepd0file.py

(pkgADCPy) c:\projects\python\ADCPy\docs>git branch
  add-docs
  add-tests1
* master
  package-prep
```

I probably want to pay attention to using the --no-ff switch next time, https://nvie.com/posts/a-successful-git-branching-model/ says "The --no-ff flag causes the merge to always create a new commit object, even if the merge could be performed with a fast-forward. This avoids losing information about the historical existence of a feature branch and groups together all commits that together added the feature. "

So we are merged locally, we now need to push those new things on master - to github.  Here is what that looks like:

```
(pkgADCPy) c:\projects\python\ADCPy\docs>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (fast-forwardable)
    package-prep pushes to package-prep (up to date)
```
"fast-forwardable" means that we are good to go to push things to github.  We are in the master branch, so we don't need to specify a branch name.  
```
(pkgADCPy) c:\projects\python\ADCPy\docs>git push origin
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/mmartini-usgs/ADCPy
   6c25b7d..b63fcde  master -> master

(pkgADCPy) c:\projects\python\ADCPy\docs>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (up to date)
```
### working on master, and then updating a feature branch

So I made some changes to master, ideally, I should have done this in the feature branch.  I didn't so let's see how I'd then correct my workflow.  These were docs related changes that I really wanted in my add-docs branch.

This time I had done the commit from inside pycharm and pushed from the command line.  What is interesting is that git push and git push origin master are all the same in this context.

```
(pkgADCPy) c:\projects\python\ADCPy>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (fast-forwardable)
    package-prep pushes to package-prep (up to date)

(pkgADCPy) c:\projects\python\ADCPy>git push
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 4 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 1.83 KiB | 935.00 KiB/s, done.
Total 5 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
To https://github.com/mmartini-usgs/ADCPy
   b63fcde..8928cc9  master -> master

(pkgADCPy) c:\projects\python\ADCPy>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (up to date)

(pkgADCPy) c:\projects\python\ADCPy>git branch
  add-docs
  add-tests1
* master
  package-prep

(pkgADCPy) c:\projects\python\ADCPy>git push origin
Everything up-to-date

(pkgADCPy) c:\projects\python\ADCPy>git push origin master
Everything up-to-date
```
With the changes on github in the master branch, I now need them over in add-docs so I can perform tidier workflow from now on.  So I move over to add-docs locally, and then fetch the changes.  The -p prunes the history from master.
```
(pkgADCPy) c:\projects\python\ADCPy>git checkout add-docs
Switched to branch 'add-docs'
Your branch is up to date with 'origin/add-docs'.

(pkgADCPy) c:\projects\python\ADCPy>git branch
* add-docs
  add-tests1
  master
  package-prep

(pkgADCPy) c:\projects\python\ADCPy>git fetch -p origin

(pkgADCPy) c:\projects\python\ADCPy>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (up to date)
    package-prep pushes to package-prep (up to date)
```
Finally, merge the changes I have fetched into the branch I'm in, e.g. merge master into add-docs.  pycharm is very smart, it also switches to add-docs.
```
(pkgADCPy) c:\projects\python\ADCPy>git branch
* add-docs
  add-tests1
  master
  package-prep

(pkgADCPy) c:\projects\python\ADCPy>git merge origin/master
Updating 6c25b7d..8928cc9
Fast-forward
 .travis.yml                          |  51 +++++++
 EPICstuff/ADCPcdf2ncEPIC.py          |   4 +-
 EPICstuff/__init__.py                |   1 +
 EPICstuff/reshapeEPIC.py             | 261 ++++++++++++++++++-----------------
 Nortekstuff/__init__.py              |   7 +-
 TODO.md                              |   6 +
 TRDIstuff/TRDIpd0tonetcdf.py         |   5 +-
 TRDIstuff/__init__.py                |   7 +-
 __init__.py                          |  10 +-
 requirements-dev.txt                 |   5 +
 setup.py                             |  45 +++---
 tests/.gitattributes                 |   1 +
 tests/9991wh000.000                  |   3 +
 tests/test_TRDIpd0_analyzepd0file.py | 147 ++++++++++++++++++++
 14 files changed, 380 insertions(+), 173 deletions(-)
 create mode 100644 .travis.yml
 create mode 100644 requirements-dev.txt
 create mode 100644 tests/.gitattributes
 create mode 100644 tests/9991wh000.000
 create mode 100644 tests/test_TRDIpd0_analyzepd0file.py
```
I can demonstrate to myself that master and add-docs are the same by `git diff add-docs master`

Now I can do some work in the add-docs feature branch and start the process all over again.

### Dealing with conflicts

So I have been doing more work in a branch, this time in my add-docs, adding doc strings, bringing the code up to PEP8, presumably not complicated changes.  Now I wish to merge into the master branch.  I have pushed all my changes to add-docs branch on github.  Now I make the merge locally.  I checkout master to switch to it and then `git merge add-docs`.  And I find I have a conflict.  Here's what that looks like:
```
(pkgADCPy) C:\projects\python\ADCPy\docs>git merge add-docs
Auto-merging EPICstuff/reshapeEPIC.py
CONFLICT (content): Merge conflict in EPICstuff/reshapeEPIC.py
Automatic merge failed; fix conflicts and then commit the result.
```
Here I know tortoise-git better than pycharm.  I right click on the offending file and use the winmerge to decide what to do.  In this case, `theirs` or the add-docs version (remember I am now in the master branch) was what I wanted. Back in pycharm: git->resolve->use theirs accepts what I want.  So now master, on my computer, is merged and as I want it.

At this point, are we merged?  I try the merge again and find that not quite... I didn't commit the result.  When I do, and try to merge, the merge is up to date.
```
(pkgADCPy) C:\projects\python\ADCPy\docs>git merge add-docs
fatal: You have not concluded your merge (MERGE_HEAD exists).
Please, commit your changes before you merge.

(pkgADCPy) C:\projects\python\ADCPy\docs>git commit -a -m "merging add-docs to master"
[master 9bc7ce1] merging add-docs to master

(pkgADCPy) C:\projects\python\ADCPy\docs>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/ADCPy
  Push  URL: https://github.com/mmartini-usgs/ADCPy
  HEAD branch: master
  Remote branches:
    add-docs     tracked
    master       tracked
    package-prep tracked
  Local branches configured for 'git pull':
    add-docs merges with remote add-docs
    master   merges with remote master
  Local refs configured for 'git push':
    add-docs     pushes to add-docs     (up to date)
    master       pushes to master       (fast-forwardable)
    package-prep pushes to package-prep (up to date)

(pkgADCPy) C:\projects\python\ADCPy\docs>git merge add-docs
Already up to date.
```
Now I can push to github.
```
(pkgADCPy) C:\projects\python\ADCPy\docs>git push origin
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 224 bytes | 224.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To https://github.com/mmartini-usgs/ADCPy
   981b23b..9bc7ce1  master -> master
```

### Deleting a branch you are finished with

Finally done putting together the very first version of my package and getting it live on Pypi, we are now done with the package-prep branch, we have made a dev branch for changes going forward.  First I `git diff master package-prep` to make sure I haven't forgotten anything.  Then I delete it locally `git branch -d package-prep` and on github with `git push origin --delete package-prep`

### Deleting a feature branch you are not finished with

So in this case, I was trying some new things out in a feature branch, I don't like where it is going and I want to abandon the effort.  In this case also, checking out some other branch was a problem, because too many changes were being overwritten.  So I had to:
```
# force a checkout to another branch, and allow changes to be lost (--force), or saved (--detach)
git checkout master --force 
# remove the branch locally
git branch -d demo2
# remove the branch remotely (on github) as well, as I had already pushed changes there
git push origin --delete demo2
```
This is why it is better to make small changes at a time, and sometimes, larger efforts can't be helped.

## syncing with a upstream master
So this is the case where you have forked a repo, and are working with it, and want to update your fork with changes from the original repo.  Everything up to now was referenced to only one remote repo, called origin.  This is your repo.  We will now add another remote repo we can work with, the one you forked from, and that will be called upstream.
First, you point to the repo you forked from.
It is explained here:  https://help.github.com/en/articles/configuring-a-remote-for-a-fork, and looks like this:
```
(mmfavs) c:\projects\python\stglib>git remote -v
origin  https://github.com/mmartini-usgs/stglib.git (fetch)
origin  https://github.com/mmartini-usgs/stglib.git (push)

(mmfavs) c:\projects\python\stglib>git remote add upstream https://github.com/dnowacki-usgs/stglib.git

(mmfavs) c:\projects\python\stglib>git remote -v
origin  https://github.com/mmartini-usgs/stglib.git (fetch)
origin  https://github.com/mmartini-usgs/stglib.git (push)
upstream        https://github.com/dnowacki-usgs/stglib.git (fetch)
upstream        https://github.com/dnowacki-usgs/stglib.git (push)

(mmfavs) c:\projects\python\stglib>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/stglib.git
  Push  URL: https://github.com/mmartini-usgs/stglib.git
  HEAD branch: master
  Remote branches:
    fix_Bat_106 tracked
    grossman    tracked
    master      tracked
  Local branch configured for 'git pull':
    master merges with remote master
  Local ref configured for 'git push':
    master pushes to master (up to date)

(mmfavs) c:\projects\python\stglib>git remote show upstream
* remote upstream
  Fetch URL: https://github.com/dnowacki-usgs/stglib.git
  Push  URL: https://github.com/dnowacki-usgs/stglib.git
  HEAD branch: master
  Remote branches:
    fix-clockerr new (next fetch will store in remotes/upstream)
    fix_Bat_106  new (next fetch will store in remotes/upstream)
    grossman     new (next fetch will store in remotes/upstream)
    master       new (next fetch will store in remotes/upstream)
  Local ref configured for 'git push':
    master pushes to master (local out of date)
```
Now we can get the latest from 'upstream' and merge it locally.
```
(mmfavs) c:\projects\python\stglib>git fetch upstream
remote: Enumerating objects: 266, done.
remote: Counting objects: 100% (266/266), done.
remote: Compressing objects: 100% (35/35), done.
remote: Total 406 (delta 233), reused 261 (delta 231), pack-reused 140
Receiving objects: 100% (406/406), 83.19 KiB | 6.40 MiB/s, done.
Resolving deltas: 100% (297/297), completed with 33 local objects.
From https://github.com/dnowacki-usgs/stglib
 * [new branch]      fix-clockerr -> upstream/fix-clockerr
 * [new branch]      fix_Bat_106  -> upstream/fix_Bat_106
 * [new branch]      grossman     -> upstream/grossman
 * [new branch]      master       -> upstream/master
 * [new tag]         v0.1.0       -> v0.1.0
(mmfavs) c:\projects\python\stglib>git remote show origin
* remote origin
  Fetch URL: https://github.com/mmartini-usgs/stglib.git
  Push  URL: https://github.com/mmartini-usgs/stglib.git
  HEAD branch: master
  Remote branches:
    fix_Bat_106 tracked
    grossman    tracked
    master      tracked
  Local branch configured for 'git pull':
    master merges with remote master
  Local ref configured for 'git push':
    master pushes to master (up to date)
(mmfavs) c:\projects\python\stglib>git branch
* master
(mmfavs) c:\projects\python\stglib>git checkout master
Already on 'master'
Your branch is up to date with 'origin/master'.
(mmfavs) c:\projects\python\stglib>git merge upstream/master
Auto-merging stglib/rsk/rsk2cdf.py
CONFLICT (content): Merge conflict in stglib/rsk/rsk2cdf.py
Auto-merging stglib/rsk/cdf2nc.py
CONFLICT (content): Merge conflict in stglib/rsk/cdf2nc.py
Auto-merging stglib/core/cmd.py
Auto-merging setup.py
Automatic merge failed; fix conflicts and then commit the result.
```
In this case the remote has diverged significantly from my fork.  I could delete this version and create a new fork.  However, there were only two files involved, so I simply accepted "their" version, committed the result and pushed my local master branch to origin (my fork).

### Forks
So I have a fork of another package.  I want to use either the original package if I'm doing my regular work, or the fork, if I'm adding new things and testing them out.  I need both to make comparisons and vet what I'm developing.  The fork has a different directory name, package_fork, on my local drive like so:
```
# the addition of --branch branch_name lets me bring down the branch I'm doing development on, 
# otherwise, if the branch is not specified, it will be the master branch
git clone https://github.com/mmartini-usgs/stglib.git stglib_fork --branch branch_name
```
To work with the fork, explicitly reference it on my local machine
```
import sys
sys.path.append('e:\\python\\package_fork\\')
# to insure the above path is seen first, use sys.path.insert(0,'e:\\python\\package_fork\\')
import package
# or use the installed package original, do as usual
import package
```
And what about git?  When in the package_fork directory, and trying to push, origin isn't recognized, because on github, the package's name does not have "_fork" added to it.  So we can be explicit, and instead of "origin" we can use the fork's URL:  `git push https://github.com/mmartini-usgs/package.git the_branch_name`
Or we can set origin to be something - I haven't tested that with the fork yet.

Found this little factoid:
`git fetch upstream && git diff remotes/upstream/master master > changes.diff`
here: https://gist.github.com/steren/1538982

### Squashing commits
I have not had a lot of luck with this yet.  So far in my working, I have ended up with many commits and pushed to github in order to make sure things work with Travis.  Here are a couple of hints on how it might go that I have learned so far:  
You can `git rebase -i HEAD~4` or `git rebase -i xxxxxxxxxxxxxxxxxxxx` where the second case includes the SHA of the commit to go back to.  These links give more information:
* https://github.com/todotxt/todo.txt-android/wiki/Squash-All-Commits-Related-to-a-Single-Issue-into-a-Single-Commit
* https://github.com/wprig/wprig/wiki/How-to-squash-commits
* https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges
* https://github.blog/2016-04-01-squash-your-commits/
My takeaway is that the squash only works if you don't have too many commits, and it is best done once all features are merged into the master branch.  The squash can also be done by the repo manager when merging.

### More References:
* Project contributions:  https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project
* http://xarray.pydata.org/en/stable/contributing.html#creating-a-branch
* https://nvie.com/posts/a-successful-git-branching-model/
* https://stackoverflow.com/questions/9529497/what-is-origin-in-git
* https://www.git-tower.com/learn/git/glossary/origin
* https://stackoverflow.com/questions/1709177/git-pull-a-certain-branch-from-github
* https://stackabuse.com/git-merge-branch-into-master/
* updating a feature branch https://gist.github.com/santisbon/a1a60db1fb8eecd1beeacd986ae5d3ca
* https://stackoverflow.com/questions/5330145/when-to-delete-branches-in-git
* updating a fork right on github using pull requests https://rick.cogley.info/post/update-your-forked-repository-directly-on-github/
* And for when you say oh ----!: https://ohshitgit.com/
* Setting the editor for git:  https://help.github.com/en/github/using-git/associating-text-editors-with-git
