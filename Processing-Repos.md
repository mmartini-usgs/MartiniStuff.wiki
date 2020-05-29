## Making new repos for processing

So I have some processing scripts and data on my local computer and I want to make these into a repo for use in cloud services like pangeo or amazon workspaces.  Here are the steps:
1. Create a new repo on github, call it the same directory name as you have locally.  You might have already made your readme.md file locally.  Github helpfully tells you what to do next.
```
echo "# CACO" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/mmartini-usgs/CACO.git
git push -u origin master
```
2. Start adding your code files and other small ancillary files.  *Do not add data*, they are too large.
3. You might be able to add *some* data, such as a csv file, if it is under 500 mb.  Or something that git lfs can handle.  Options are limited.  You are best using ftp.

## setting up your pangeo or amazon workspace
* you need to install the IOOS environment
* you need to clone stglib and install it per stglib's instructions