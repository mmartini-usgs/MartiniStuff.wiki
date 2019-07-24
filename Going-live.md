So recently I was encouraged to put one of my packages on PyPI.  Very encouraging.  Except.  I also need to learn how to package it correctly, set up testing and documentation.  This page is notes to myself on how I am learning to do that.

# setting up a package

First, organize the package correctly.  
This page is an easy to understand tutorial and what I am following:  
https://packaging.python.org/tutorials/packaging-projects/ <br>
For now, I have proceeded to the point where it says "Uploading the distribution archive"

Before uploading, I need my testing modules and documentation to be in order.  For this, to follow others at USGS, I want to use Travis CI.  And Travis CI wants me to have a PyPI login also.  

# PyPI

PyPI has a testing version, we create an account there first.