## syncing with an upstream master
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
In this case the remote has diverged significantly from my fork.  I could delete this version and create a new fork.
