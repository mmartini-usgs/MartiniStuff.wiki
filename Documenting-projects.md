Here I have notes on how I have done a first set of documentation for my ADCPy package, on windows, using sphynx.

My references are:
- https://www.sphinx-doc.org/en/master/usage/quickstart.html

At SciPy I ran into trouble assuming that I needed a linux environment of some kid on my windows box to make package documentation.  Everyone else around me assumed the same thing.  This is not the case.

Serviceable html can be built with:  

`sphinx-build -b html sourcedir builddir` 

which in my case is specifically 

`sphinx-build -b html . _build` from in the \docs directory.

The make.bat file in the \docs directory also works in windows (from the Anaconda prompt), so that once sphinx is all set up for my project, I can type `make html`


