Here are some notes on setting up Travis-CI with a package in preparation for submission to PyPI or contributing to packages.

First, the package has to have tests.  For that I am using pytest on my own package.  My reference is <br>
http://doc.pytest.org/en/latest/fixture.html

I had set up an environment for making the package as I learned how to make a package live here:  <br> 
https://github.com/mmartini-usgs/MartiniStuff/wiki/Going-live <br>
and I made a branch of my work explicitly to try out setting up packages <br>
https://github.com/mmartini-usgs/MartiniStuff/wiki/Git-branches

I got the tests working and running successfully at the command line in my Anaconda terminal.

Next I add the required files to the package for Travis to execute.  Once you have Travis linked to your project on github, tests you have set up will run automatically when you push to github.  This is super cool.  The .travis.yml file directs how virtual machines will be built, environments set up and tests run on the Travis-CI servers.

For a simple tutorial for Travis-CI I am following <br>
http://luisquintanilla.me/2018/02/18/testing-deploying-python-projects-travisci/ <br>
I did not follow the above exactly - as rather than virtualenv we are using conda environments.  The concepts are the same.  


The workflow becomes:
* edit the .travis.yml file and test code
* git commit -a -m "message here"
* git push origin the_branch_name

That last line triggers the Travis-CI testing on the server, and you can go over to your Travis-CI account and watch it go live, see the errors and output.  It's super cool.

### Travis and feature branches
So the above work flow worked for my first feature branch, package-prep.  However when I push master or add-docs branches, they don't show up on Travis, why?

References:
* https://docs.travis-ci.com/user/tutorial/
* https://stackoverflow.com/questions/35972415/python-import-fails-on-travisci-but-not-locally
* https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/use-conda-with-travis-ci.html
* https://docs.travis-ci.com/user/job-lifecycle/
* ocefpaf's pull request, thank you for getting me un-stuck: https://github.com/mmartini-usgs/ADCPy/pull/8
