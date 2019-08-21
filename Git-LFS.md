Some reminders on how to use git lfs

Installs easily following these instructions:
https://git-lfs.github.com/

It will handle files up to 2GB in size.  It stores the files somewhere other than the standard gitub and leaves pointers on github to those files.

I set up my data and demos in a separate directory at the top level of the project.
My first mistake - and this works, was to have git lfs point to the entire /data directory.  It did so dutifully, and when I went on my project page on github, for each file one can only see "stored with git lfs".  My README.md file for the demo wasn't read - instead the readme area said "stored with git lfs"

So I had to undo what I did.  This took some figuring.  While one can use the uninstall command as shown here:
https://help.github.com/en/articles/removing-files-from-git-large-file-storage

That did not remove the hooks from git, so no matter what I did - those files were still over in git lfs.  I had to remove the entire data directory from my project (delete, keep local), push to github, then reinstate git lfs for my project, go down into the directory where the specific files I wanted to track existed, and specifically track those files (`git lfs track "9991wh.cdf"` for example).  To tell git, I needed to execute

`git lfs updated`

With git lfs updating the hooks in git, I could finally add the data directory and all its sub directories back to git.  And this worked.  My code can be seen online at github and my README.md displays as it should.  

Doing this in a new directory, while in my new directory, I had to add the .gitattributes again, so it looked like this:
```
git lfs track "the_new_big_data_file"
git add .gitattributes
git add the_new_big_data_file
git commit -a -m "adding a new data file to a new directory"
git push origin the_branch_I'm_in
```

Some handy commands to remember:
- `git lfs ls-files` to list the files being tracked