

### Avoiding _FillValue in coordinate variables
CF does not want _FillValue in coordinate variables.  Avoid this by

`ds.to_netcdf('/tmp/test.nc', encoding={'lat': {'_FillValue': None}, 'lon': {'_FillValue': None}})`

Discussed here: 
https://stackoverflow.com/questions/45693688/xarray-automatically-applying-fillvalue-to-coordinates-on-netcdf-output <br>
And here: https://github.com/pydata/xarray/issues/1865 <br>
And not, specifically, in the docs, here: http://xarray.pydata.org/en/stable/io.html

### avoiding NaNs being used for _FillValue when a dataset is opened
Also documented here: https://github.com/pydata/xarray/issues/1736 <br>
I don't have an answer yet

<br> Much of this is thanks to Ellyn's reviews