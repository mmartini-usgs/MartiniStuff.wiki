So this is a concept in git I found a little harder to grok than in SVN, for whatever reason.  I have put here a session where I created a branch, with the output, to remind myself of how the pointers are changed when one sets up a branch.  I like xarray's example here:  http://xarray.pydata.org/en/stable/contributing.html#creating-a-branch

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
References:
* https://nvie.com/posts/a-successful-git-branching-model/