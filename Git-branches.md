So this is a concept in git I found a little harder to grok than in SVN, for whatever reason.  I have put here a session where I created a branch worked with it, merged someone's pull request, with the output, to remind myself of how the pointers are changed when one works with branches.  

Note to self - git checkout switches between branches.  Note how the asterisk changes below.  

```
(base) C:\Users\mmartini>conda activate mmfavs

(mmfavs) C:\Users\mmartini>cd c:\projects\python\ADCPy

(mmfavs) c:\projects\python\ADCPy>git branch --help

(mmfavs) c:\projects\python\ADCPy>git branch
* master

(mmfavs) c:\projects\python\ADCPy>git branch add-tests1

(mmfavs) c:\projects\python\ADCPy>git branch
  add-tests1
* master

(mmfavs) c:\projects\python\ADCPy>git checkout add-tests1
Switched to branch 'add-tests1'

(mmfavs) c:\projects\python\ADCPy>git branch
* add-tests1
  master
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

References:
* http://xarray.pydata.org/en/stable/contributing.html#creating-a-branch
* https://nvie.com/posts/a-successful-git-branching-model/
* https://stackoverflow.com/questions/9529497/what-is-origin-in-git
* https://www.git-tower.com/learn/git/glossary/origin
* https://stackoverflow.com/questions/1709177/git-pull-a-certain-branch-from-github
