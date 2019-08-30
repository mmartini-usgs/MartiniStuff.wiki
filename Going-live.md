So recently I was encouraged to put one of my packages on PyPI.  Very encouraging.  Except.  I also need to learn how to package it correctly, set up testing and documentation.  This page is notes to myself on how I am learning to do that.

This page also assumes that you have made yourself a repository, per https://help.github.com/en/articles/create-a-repo


# setting up a package and practicing the upload process

First, organize the package correctly.  
Here is the tutorial I am following and some references that were helpful:  
- https://packaging.python.org/tutorials/packaging-projects/ 
- https://docs.python.org/3/tutorial/modules.html
- https://timothybramlett.com/How_to_create_a_Python_Package_with___init__py.html
Note that in the instructions, they call python3, where in my installation I call python.

I succeeded in making my test distribution on the test.pypi.org site.  I was able to install it OK, version 0.0.0.  However when I went to import it in jupyter notebook, I got an error.  I had a typo in one of the sub-modules.  SO I fixed this as follows:
- made edits to the `__init__.py` that were needed
- changed the version number in setup.py to 0.0.1
- made the new package, `python setup.py sdist bdist_wheel`, and a version 0.0.1 appears in my dist directory
- uploaded it: `python -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*` and a new version appears in my test account, note that a trailing / is necessary in the url.  
- Now I need to install it, and if simply installing ADCPy, pip tells me I already have ADCPy.  I could remove it, and instead I install the new version explicitly:  `python -m pip install --index-url https://test.pypi.org/simple/ --no-deps ADCPy==0.0.1`
- I can see my uploaded builds here:  https://test.pypi.org/manage/project/adcpy/releases/
- After making more changes I try an upload again, using the `python -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*`.  
- Pypi, will not allow a file name that has been used before - ever.  One gets around this by incrementing the version number in setup.py, and as I am practicing, I have ended up with a lot of versions.  So be sure to use versioning such as x.y.z and increment the z part for all this foolishness. I also was deleting the other versions, and one can avoid that by using `--skip-existing`.  Pypi.org does this by intent, to avoid confusion down the line, so as I learn, there will simply be a ton of versions.

# going live for reals on pypi.org

- first, I had to make another account on pypi.org, this is separate from the test version above.
- I checked to be sure there wasn't already and adcpy on pypi.org
- rolled back my version to 0.0.0, and removed all the old versions in the dist directory, those were practice
- committed and pushed to github, confirmed the travis tests have passed
- remade my package (`python setup.py sdist bdist_wheel`)
- uploaded to my my new pypi.org account (`python -m twine upload dist/*`), and confirmed it was there.
- test that pip install adcpy works
- find out that I have some fun issues with imports, it turns out, to import my modules, they are not all grouped under ADCPy, rather as the separate directories under ADCPy.  As per this site:  https://realpython.com/python-application-layouts/ I plan to keep the sub-modules separate for now, as two of them deal with different instruments.
- get the badges!  https://github.com/dwyl/repo-badges

# ways to test things before going live - a summary
So what if you have made some changes and you aren't ready to go public.  They are on a dev branch, say.  There are a other ways you can import your code:
* importing and running your code from the project directory, without installing it.  Installing the code means that conda or pip will make a copy of it over in the area where your conda setup is kept and telling python where to look.  You can tell python to look locally without doing an install with this:
```
import sys
sys.path.append('c:\pat\to\mypackage\')
import mypackage
```
* or can do an install locally.  From the package directory that you have cloned it from github, or have on your local drive, do `pip install -e . --no-deps`.  This has been handy for a sanity test of something on a specific branch that is not master.
* or if you are fixing to make something live and pushing it to test.pypi.org, you can install from there and even give an explicit version number `python -m pip install --index-url https://test.pypi.org/simple/ --no-deps mypackage==0.0.1`
* finally for completeness there is the full fledged from pypi `pip install mypackage`

References:
- https://pypi.org/help/#file-name-reuse
- https://stackoverflow.com/questions/52016336/how-to-upload-new-versions-of-project-to-pypi-with-twine
- https://buildmedia.readthedocs.org/media/pdf/twine/latest/twine.pdf
- https://realpython.com/python-application-layouts/
