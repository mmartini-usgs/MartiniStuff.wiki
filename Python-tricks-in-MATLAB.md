= Calling python from MATLAB = 

Why?  Because we have a ton of old code in MATLAB and who has the time to rewrite all that?
We are writing new things in python.  And I want to see if python really is the Swiss Army Knife everyone says it is.  And by the way, this is all from the Windows perspective.  So don't give me guff about windows or MATLAB please.

So you need to know where your python is.<br>
For that, open an anaconda prompt and type
```conda info```
Note the path under "base environment", this is where your python.exe is.

Open MATLAB.<br>  
We need to tell MATLAB where to find python.
```% make sure python is set up
pyversion c:\your_python_path_from_above\python.exe
pyversion
```

Now we will sort of follow "Call User-Defined Python Module" help page.

Make the little mymod.py file using your favorite text editor (the MATLAB editor is fine).<br>
```
# mymod.py
"""Python module demonstrates passing MATLAB types to Python functions"""
def search(words):
    """Return list of words containing 'son'"""
    newlist = [w for w in words if 'son' in w]
    return newlist

def theend(words):
    """Append 'The End' to list of words"""
    words.append('The End')
    return words
```
Now tell MATLAB where to find your new .py file:
```insert(py.sys.path,int32(0),'the_path_to_py_file');```<br>
or if your .py file is in the local directory, you could do:
```insert(py.sys.path,int32(0),pwd);```<br>

Try it out:<br>
```
N = py.list({'Jones','Johnson','James'})
names = py.mymod.search(N)
```

Now go write some python.







