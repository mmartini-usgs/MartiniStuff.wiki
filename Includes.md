Yes, includes to remember
And more bad formatting.  How to have a code comment (blockquote) without it being a heading and the other code losing all newlines still escapes me (even with escapes).

import os
import glob
import netCDF4 as nc
from netCDF4 import num2date
import numpy as np
from matplotlib import pyplot as plt

import sys
\# this is important in order to import my package which is not on the python path
sys.path.append('c:\projects\python\ADCPy')
from EPICstuff.EPICmisc import EPICtime2datetime as ep2dt