**Using sphinx**

Here I have notes on how I have done a first set of documentation for my ADCPy package, on windows, using sphinx.  This is the widely recommended package for automatically generating docs fora  variety of purposes, html, LaTex, etc.

I started with: https://www.sphinx-doc.org/en/master/usage/quickstart.html

At SciPy I ran into trouble assuming that I needed a linux environment of some kid on my windows box to make package documentation.  Everyone else around me assumed the same thing.  This is not the case.

Serviceable html can be built with:  

`sphinx-build -b html sourcedir builddir` 

which in my case is specifically 

`sphinx-build -b html . _build` from in the \docs directory.

The make.bat file in the \docs directory also works in windows (from the Anaconda prompt), so that once sphinx is all set up for my project, I can type `make html` though I do not find the original command so onerous.

**Doing it once, in one place and only one place**

I wanted to be able to write documentation once, and only once.  Thus, I need a format that will display well in Juyter notebook (using pring(myfunction.__doc__) and also be readable by sphinx (reStructuredText).  So far, I have had good luck writing to the function definition style listed here: https://pythonhosted.org/an_example_pypi_project/sphinx.html#function-definitions and including the sphinx.ext.napoleon in the extensions list in conf.py.

With this approach I am very close to what I want, except I don't yet have all the functions in a module getting parsed properly.

In spite of some minor markup issues, I now have my package on pypi and therefore need the docs on readthedocs.org.  This was straightforward - make an account on readthedocs.org and link it to github.  Then select the project.  My current problem is that I'm updating a branch, and readthedocs is building what is in master.  This was easily solved by pointing to the branch in the readthedocs build settings in project settings -> advanced settings -> default branch.

I am still having trouble getting the .rst file structure correct.

Here is a second way to do the docs, and to automatically have the .rst files generated.  In my add-docs branch, I delete everything from the previous attempt.  I follow https://gisellezeno.com/tutorials/sphinx-for-python-documentation.html.  

In 'conf.py' I made the following adjustments:
* I was not asked about autodoc, so  had to manually add 'sphinx.ext.autodoc' to extensions 
* did the path setup, with '..' as the path to my code

Then ran `sphinx-apidoc -f -o source ..` to generate the .rst file structure

And have discovered that the way my module is structured is a problem here in the docs as well as how things are loaded.  I will indeed need to restructure it.

### speaking of markdown
How many different kinds of markdown are there, anyway?  Just choosing the right markdown for this wiki was a chore,and I am still not sure.  Here is a Swiss army knife for markdown:  https://pandoc.org/

References
* Sphinx markdown https://pythonhosted.org/an_example_pypi_project/sphinx.html
* http://docutils.sourceforge.net/docs/user/rst/quickref.html
* https://docs.python-guide.org/writing/documentation/
* https://gisellezeno.com/tutorials/sphinx-for-python-documentation.html
* https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html
* https://www.jetbrains.com/help/pycharm/2019.1/type-syntax-for-docstrings.html
* http://docutils.sourceforge.net/docs/ref/rst/restructuredtext.html

