### More Jupyter tricks

Specify the browser to use:
1. First find the jupyter config directory with `jupyter --config-dir`
2. Then edit this setting in jupyter_notebook_config.py as follows `c.NotebookApp.browser = u'C:/Program Files (x86)/Google/Chrome/Application/chrome.exe %s' ` and note that the direction of the slash and the u at the beginning are important.  
(thanks to https://stackoverflow.com/questions/55554351/no-web-browser-found-could-not-locate-runnable-browser-jupyter-notebook)

Specify the directory to be in (or the top-level):  `jupyter-notebook --notebook-dir 'the_path'` or set this line `c.NotebookApp.notebook_dir = 'C:\\Users\\Username'` in jupyter_notebook_config.py as you see fit.  This is especially helpful in windows when you have data on a different drive.

### Some helpful `magics` to remember:

**Insure tab completion**

From https://stackoverflow.com/questions/33665039/tab-completion-does-not-work-in-jupyter-notebook-but-fine-in-ipython-terminal?r=SearchResults
```
%config IPCompleter.greedy=True 
```

### My favorite notebooks:
* Check cftime https://gist.github.com/mmartini-usgs/6d6ebd5dab437928b20b25b0b143c0cf

