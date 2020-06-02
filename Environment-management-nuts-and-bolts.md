Here is a good explanation of conda, pip, etc.:  https://towardsdatascience.com/a-guide-to-conda-environments-bc6180fc533.  Mainly, you want to stick with conda.  Pip has it's place, however.

### conda + pip
When you install the IOOS environment from the environment.yml file, it take the packages listed in that file and gets them from conda's pre-tested library of sources.  But what if you have a local package you want to add to your environment, like stglib?  First, you need to have pip installed, which is probably not listed as part of conda, since conda does it's own installation.  You need to clone the package from github, install pip, go to where the package is on your hard drive, and execute pip install your-package.  Or, you can add it to the bottom of your environment.yml file like this:

```
  # this line installs pip
  - pip
  # this line uses pip to install things not accessible by conda
  - pip:
    # need to previosly clone stglib from github
    # stglib is at https://github.com/dnowacki-usgs/stglib.git
    - C:/projects/python/stglib    
```

Here's a little explanation from RealPython that shows what's going on when you activate and deactivate
```
# Virtual Environments ("virtualenvs") keep
# your project dependencies separated.
# They help you avoid version conflicts
# between packages and different versions
# of the Python runtime.

# Before creating & activating a virtualenv:
# `python` and `pip` map to the system
# version of the Python interpreter
# (e.g. Python 2.7)
$ which python
/usr/local/bin/python

# Let's create a fresh virtualenv using
# another version of Python (Python 3):
$ python3 -m venv ./venv

# A virtualenv is just a "Python
# environment in a folder":
$ ls ./venv
bin      include    lib      pyvenv.cfg

# Activating a virtualenv configures the
# current shell session to use the python
# (and pip) commands from the virtualenv
# folder instead of the global environment:
$ source ./venv/bin/activate

# Note how activating a virtualenv modifies
# your shell prompt with a little note
# showing the name of the virtualenv folder:
(venv) $ echo "wee!"

# With an active virtualenv, the `python`
# command maps to the interpreter binary
# *inside the active virtualenv*:
(venv) $ which python
/Users/dan/my-project/venv/bin/python3

# Installing new libraries and frameworks
# with `pip` now installs them *into the
# virtualenv sandbox*, leaving your global
# environment (and any other virtualenvs)
# completely unmodified:
(venv) $ pip install requests

# To get back to the global Python
# environment, run the following command:
(venv) $ deactivate

# (See how the prompt changed back
# to "normal" again?)
$ echo "yay!"

# Deactivating the virtualenv flipped the
# `python` and `pip` commands back to
# the global environment:
$ which python
/usr/local/bin/python
```
### the environment I couldn't remove
So I created an environment called MMfavs.  Then I created one called mmfavs.  At some point I removed one - or the other - or I deleted the directory of one of them - or I botched a `conda env remove`.  The end result was a `conda env list` which listed MMfavs and mmfavs but only MMfavs existed in C:\Users\mmartini\AppData\Local\Continuum\miniconda3\envs.  Now what?  The answer was to remove the line for mmfavs in C:\Users\mmartini\.conda\environments.txt.  

### Other factoids
* Conda configuration is a file called .condarc, the location of which can be found with `conda config --help` or `conda info`
* if you are monkeying around with code, environments, while you develop, and thus need to use pip, consider these options:
    * -e: Install a project in editable mode (i.e. setuptools “develop mode”) from a local project path or a VCS url.
    * --no-deps:  Don’t install package dependencies.  You don't want to muck up your nice conda curated environment.  You want your new code to work well in that context.

References:
* https://stackoverflow.com/questions/42309333/explanation-of-different-conda-channels