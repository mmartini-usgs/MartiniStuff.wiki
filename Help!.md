This is a page of miscellaneous little things that have helped me help myself.

There is always, of course, the canonical documentation online, that you can get to via github, or readthedocs.io, or pydata.org, and it can vary by package exactly where to look.  So often it's convenient to get information right where you are working.

### General information about a package

You are in jupyter-notebook and you want to figure out what something is, the methods it has, and the syntax, try these:
Let's import something:  `import xarray as xr` and then find out about it.
`help(xr)` prints the docstring:
```
Help on package xarray:

NAME
    xarray - # flake8: noqa

PACKAGE CONTENTS
    _version
    backends (package)
    coding (package)
    conventions
    convert
    core (package)
    plot (package)
    testing
    tests (package)
    tutorial
    ufuncs
    util (package)

DATA
    absolute_import = _Feature((2, 5, 0, 'alpha', 1), (3, 0, 0, 'alpha', 0...
    division = _Feature((2, 2, 0, 'alpha', 2), (3, 0, 0, 'alpha', 0), 8192...
    print_function = _Feature((2, 6, 0, 'alpha', 2), (3, 0, 0, 'alpha', 0)...

VERSION
    0.10.8

FILE
    c:\users\mmartini\appdata\local\continuum\miniconda3\envs\ioos\lib\site-packages\xarray\__init__.py
```
There might also be information if you `print(xr.__doc__)' and in xarray's case, this does nothing, simpy because the developers haven't put anything there yet.  Xarray is very new.  Pandas, however:
```
import pandas as pd
print(pd.__doc__)

pandas - a powerful data analysis and manipulation library for Python
=====================================================================

**pandas** is a Python package providing fast, flexible, and expressive data
structures designed to make working with "relational" or "labeled" data both
easy and intuitive. It aims to be the fundamental high-level building block for
doing practical, **real world** data analysis in Python. Additionally, it has
the broader goal of becoming **the most powerful and flexible open source data
analysis / manipulation tool available in any language**. It is already well on
its way toward this goal.

Main Features
-------------
Here are just a few of the things that pandas does well:

  - Easy handling of missing data in floating point as well as non-floating
    point data.
  - Size mutability: columns can be inserted and deleted from DataFrame and
    higher dimensional objects
  - Automatic and explicit data alignment: objects can be explicitly aligned
    to a set of labels, or the user can simply ignore the labels and let
    `Series`, `DataFrame`, etc. automatically align the data for you in
    computations.
  - Powerful, flexible group by functionality to perform split-apply-combine
    operations on data sets, for both aggregating and transforming data.
  - Make it easy to convert ragged, differently-indexed data in other Python
    and NumPy data structures into DataFrame objects.
  - Intelligent label-based slicing, fancy indexing, and subsetting of large
    data sets.
  - Intuitive merging and joining data sets.
  - Flexible reshaping and pivoting of data sets.
  - Hierarchical labeling of axes (possible to have multiple labels per tick).
  - Robust IO tools for loading data from flat files (CSV and delimited),
    Excel files, databases, and saving/loading data from the ultrafast HDF5
    format.
  - Time series-specific functionality: date range generation and frequency
    conversion, moving window statistics, moving window linear regressions,
    date shifting and lagging, etc.
```

So that's pandas.  Well what are it's methods?  Do I really have to look online to find all these?  In the interest of brevity, we will switch back to xarray for the example.  What are xarray's methods and properties?
```
dir(xr)

['CFTimeIndex',
 'Coordinate',
 'DataArray',
 'Dataset',
 'IndexVariable',
 'MergeError',
 'SerializationWarning',
 'Variable',
 '__builtins__',
 '__cached__',
 '__doc__',
 '__file__',
 '__loader__',
 '__name__',
 '__package__',
 '__path__',
 '__spec__',
 '__version__',
 '_version',
 'absolute_import',
 'align',
 'apply_ufunc',
 'as_variable',
 'auto_combine',
 'backends',
 'broadcast',
 'broadcast_arrays',
 'coding',
 'concat',
 'conventions',
 'core',
 'decode_cf',
 'division',
 'dot',
 'full_like',
 'merge',
 'ones_like',
 'open_dataarray',
 'open_dataset',
 'open_mfdataset',
 'open_rasterio',
 'open_zarr',
 'plot',
 'print_function',
 'register_dataarray_accessor',
 'register_dataset_accessor',
 'save_mfdataset',
 'set_options',
 'show_versions',
 'testing',
 'tutorial',
 'ufuncs',
 'util',
 'where',
 'zeros_like']
```
The techniques above also work in a python console or window.

### Git help
You can type help at the anaconda prompt.  Then you can also go here:  https://ohshitgit.com/ or a myriad of other places on the internet.

