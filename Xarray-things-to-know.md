

### Avoiding _FillValue in coordinate variables
CF does not want _FillValue in coordinate variables.  Avoid this by

`ds.to_netcdf('/tmp/test.nc', encoding={'lat': {'_FillValue': None}, 'lon': {'_FillValue': None}})`

Discussed here: 
https://stackoverflow.com/questions/45693688/xarray-automatically-applying-fillvalue-to-coordinates-on-netcdf-output <br>
And here: https://github.com/pydata/xarray/issues/1865 <br>
And not, specifically, in the docs, here: http://xarray.pydata.org/en/stable/io.html

### Avoiding NaNs being replaced _FillValue when a dataset is written
Xarray natively replaces all _FillValue with NaN.
This is a problem when writing the file back to disk with to_netcdf.
Here's a work around.  Docs:  http://xarray.pydata.org/en/stable/io.html#reading-encoded-data
```
# save the fill values we will need
# ds = an xarray dataset
# var_fills = a dict of {varname : fill value} including coordinate variables
def get_fill_values(ds):
    var_fills = {}
    for var in ds.variables.items():
        # var = tuple(var_name, var_object)
        
        # this method positivley sets coordinate variables to False
        #try:
        #    var_fills[var[0]] = var[1].encoding['_FillValue']
        #except KeyError:
        #    # coordinate variables should not have fill values
        #    var_fills[var[0]] = False
        
        # this method is succint, and depnds on coordinate variables
        # _FillValue remaining untouched by xarray
        if '_FillValue' in var[1].encoding:
            var_fills[var[0]] = var[1].encoding['_FillValue']
    
    return var_fills
        
# restore original fill values 
# ds = an xarray dataset
# fills = dict of variable names : fill value
def apply_fill_values(ds, var_fills):
    for varname in var_fills.keys():
        if varname in ds:
            ds[varname].encoding['_FillValue'] = var_fills[varname]
    
    return ds
```
Implemented as
```
fills = get_fill_values(ds)
dsnew = apply_fill_values(ds, fills)
```
before calling ds.to_netcdf

<br> Much of this is thanks to Ellyn's reviews