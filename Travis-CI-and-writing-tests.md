Here are some notes on setting up Travis-CI with a package in preparation for submission to PyPI or contributing to packages.

First, the package has to have tests.  For that I am using pytest on my own package.  My reference is <br>
http://doc.pytest.org/en/latest/fixture.html <br>
The key is to pay attention to the naming of the file and the functions in the test file.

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
So the above work flow worked for my first feature branch, package-prep.  However when I push master or add-docs branches, they don't show up on Travis, why?  Because travis.yml could not be parsed.  This could be seen over on the "requests" page.

### the travis.yml explained
Here is what worked well for conda that ocefpaf fixed up for me, with explanatory comments.  Don't cut and paste this code and use it without removing the # lines
```
# this setup for Travis recommended by a the conda-forge maintainer ocefpaf
notifications:
  email: false

language: minimal

# this build matrix will set up parallel jobs
# https://docs.travis-ci.com/user/build-matrix/
# each is independent - the tarball will be built no matter what happens with the tests
matrix:
  fast_finish: true
  include:
    - name: "python-3.6"
      env: PY=3.6
    - name: "python-3.7"
      env: PY=3.7
    - name: "tarball"
      env: PY=3.7

before_install:
  # Install miniconda and create TEST env.
  - |
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
    bash miniconda.sh -b -p $HOME/miniconda
    export PATH="$HOME/miniconda/bin:$PATH"
    conda config --set always_yes yes --set changeps1 no --set show_channel_urls true
    conda update --quiet conda
    conda config --add channels conda-forge --force
    conda config --set channel_priority strict
    conda config --set safety_checks disabled
    conda create --name TEST python=$PY --file requirements.txt --file requirements-dev.txt
    source activate TEST
    conda info --all

install:
  - pip install -e . --no-deps --force-reinstall

script:
  - if [[ $TRAVIS_JOB_NAME == python-* ]]; then
      cp -r tests/ /tmp ;
      # the pytest call invokes the following:
      # -n is the pytest-xdist parameter for number of parallel CPUs to use, speeds things up
      # -rxs ia a report of xfailed, skipped
      # with &&, subsequent commands only run if prior executes are successful
      pushd /tmp && pytest -n 2 -rxs tests && popd ;
    fi

  - if [[ $TRAVIS_JOB_NAME == 'tarball' ]]; then
      pip wheel . -w dist --no-deps ;
      check-manifest --verbose ;
      twine check dist/* ;
    fi
```

### data files and relative directories
We have large data files, large by github and travis standards, even when we make the very small.  For testing, I have some small files on github, and these have already triggered the "data transfer threshold" which required a fee ($60 per year for 600 GB/year bandwidth and 50 GB of storage).  For now, I am well below this, and we will see if this is something that is feasible.  I imagine it will become a problem if lots of people download or fork ADCPy
To make sure data transfers and storage are minimized, I wanted to have the data in a data directory that might be moved somewhere else if necessary, and figuring out how to do the relative paths right with the strings etc. was a bit of a chore.  Filipe's preferred way to run on Travis copied the tests over to a temporary directory and this made it difficult to get to the data.  I might figure that out later. For now, I removed the directory change so that the travis run command is merely `pytest -n 2 -rxs tests ;` and then the test setup is like this:
```
here = Path(__file__).parent

@pytest.fixture
def trdipd0_analyzepd0file():
    import TRDIstuff.TRDIpd0tonetcdf as TRDIpd0
    print('here is %s' % here)
    pd0file = here.joinpath(r'../data/demo1/9991wh000.000')  # this works both locally and on Travis!
    maxens, enslen, ensdata, startofdata = TRDIpd0.analyzepd0file(pd0file)
    return maxens, enslen, ensdata, startofdata
```

References:
* https://docs.travis-ci.com/user/tutorial/
* https://stackoverflow.com/questions/35972415/python-import-fails-on-travisci-but-not-locally
* https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/use-conda-with-travis-ci.html
* https://docs.travis-ci.com/user/job-lifecycle/
* ocefpaf's pull request, thank you for getting me un-stuck: https://github.com/mmartini-usgs/ADCPy/pull/8
