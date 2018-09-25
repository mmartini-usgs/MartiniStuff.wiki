
= Start Here to learn Python =

Or what Marinna learned the super hard way.  Especially if you are already an experienced programmer.  On this page is what the cool kids may forget to tell you.  You need a foundation of tools that are the environment in which you will use python, in order to learn python quickly.  Sure, you can install just any old python and massage some ASCII files, make some matplotlib plots.  We (and you) will want to do more than that - much more, once you catch the python bug.

Install anaconda using this guide:
http://ioos.github.io/notebooks_demos/other_resources/

But don't start learning python yet!! First, learn about environments.

== Environments in Python ==

We like this: [https://medium.freecodecamp.org/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c].  

You'll need to know how to make new ones, delete old ones and update them.
How to use pip (yes, pip, sometimes it will be pip and not conda) to install something cool in a new environment and if it doesn't work out, get rid of the corrupted environment.  How to make a .yml file of your best working environment so you can recreate it later if all goes to H in a hand basket.  Because it will.

The reason we like conda is because it is a monitored sand box for you to work in.  The reason we like the IOOS environment is that people are behind the scenes checking for package compatibility and fixing issues.  Pip has to recompile the package locally - functionality is not guaranteed.

Next, learn the ins and outs of Jupyter-Notebook.

== Jupyter Notebook ==

(need a good link here)
Windows folks, we are sorry, Jupyter is incapable of seeing directories above its startup or on other drives.  So learn where your config file is and choose a starting place.  If you aren't sure in which directory to find your jupyter_notebook_config.py file, you can type `jupyter --config-dir` and if you don't find the file there, you can create it by typing
`jupyter notebook --generate-config`.

Then set:
`c.NotebookApp.notebook_dir = 'c:/users/myusername'`
or set it to whatever path is most convenient for you to start in.  I use my data drive, e:


For Jupyter you will also want these extensions:
`conda install  jupyter_contrib_nbextensions`
And in a Jupyter-notebook under Edit -> nbextensions config you will want to install the gist extension

See this for more info:
http://jupyter-notebook.readthedocs.io/en/latest/config.html

Need a learning Jupyter link here

Understand what a magic is.
If you haven't worked in LINUX, learn about ls, and some other unix specific expressions that are handy for python

== Anaconda Navigator ==
In a nutshell, don't use it.  My attempts to use its shiny Windows interface has ruined more anaconda environments and got me in heaps of trouble.  Fixing those is what taught me about environments, I don't recommend that learning path.  So if you are uncomfortable with Anaconda prompt command line stuff, practice until you are comfortable.  See Environments above.

You are still not ready for python!

Now, you have a chicken and egg problem.  You need git on your local machine to interact with github, and you need github to have something with which to use git.  So just do the next two steps together.

== Git ==

Git is essential to coding in modern world, especially in the science world.  It's another repository and code maintenance system.
Here is where to get it:  https://git-scm.com/
With Git comes Git bash, a LINUX bash shell, so now you have LINUX on your windows box, too!
I work on windows, so I like Tortoise Git https://tortoisegit.org/ which has some very helpful explanations in its help files.  
Here is one option to learn git:  https://www.codecademy.com/learn/learn-git (is this the best link for learning git?)

== Github ==

So you have git.  Let's get some code... and set up a place to stash your own creations.  Get yourself an account at Github:  https://github.com/
USGS folks, we have a naming convention going over on github, your first initial+last name+dash+usgs.  For example, this account:  https://github.com/rsignell-usgs.  See if you can match that avatar pic for coolness.

Finally -- python!

== Learning python ==

Even though I had been to some boot camps and read some books, I found this course worth the time:  https://www.udemy.com/complete-python-bootcamp/learn/v4/overview
I took a week of focused work to listen to the videos and do the exercises.

There.  Those are the basic tools.  Now go play... 

So you are coding now... and it's time to update, how do you do that?

== Miniconda Maintenance ==

Here's how I like to update my conda installation.  Open you anaconda prompt, and do these in the order in which they are listed:
1. `conda update -n root conda`  to update conda itself
2. `conda update --all` to update all root packages
3. `activate IOOS` get into the IOOS environment
4. ` conda update --all` to update packages in the IOOS environment
5. repeat 3 and 4 for each environment you have.  Don't know what you have?  use `conda env list`

= Advanced Python Tools and Topics =

Things to fill in:
* python can't handle windows paths, yes you always need `\\` and it's a pain
* spyder and IDE
* examples of list comprehensions
* packages
* netcdf, xarray, dask and Marinna's syntax confusion (`nc['varname'][:] ~ ds.val.values` and don't forget it!)
* visualizations

back to Python Topic page https://cmgsoft.repositoryhosting.com/trac/cmgsoft_m-cmg/wiki/python_topics

Written by Marinna Martini https://github.com/mmartini-usgs