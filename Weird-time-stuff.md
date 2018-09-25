Time in python.  No comment.  

to get the elapsed time between to datetimes in something practical like a *float*

note here we have read some CF times from a netCDF4 file <br>
tfirst = num2date(contcdf['time'][1],contcdf['time'].units) <br>
tlast = num2date(contcdf['time'][-1],contcdf['time'].units)<br>
print('file goes from {} to {}'.format(tfirst,tlast))<br>

file goes from 2017-01-22 15:01:46.500000 to 2017-01-27 02:15:53

ss = (tlast-tfirst).total_seconds()<br>
whatami(s)

386046.5 is <class 'float'>
