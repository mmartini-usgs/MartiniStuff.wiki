Here I collect some of the idiosyncrasies to know about using xarray

xarray inherits **a lot** of methods from Pandas.  But not everything!  This little fact constantly trips me up.  However, if you can't find information in the xarray documentation, try the Pandas docs (https://pandas.pydata.org/docs/index.html).

`ds.P_1ac` is the same as `ds['P_1ac']` and the latter is more useful as it avoids hard coding of variable names.

The syntax varies between the netCDF4, xarray and other packages: (`nc['varname'][:] != ds.val.values` and don't forget it!)

### time
Xarray is happiest when time is expressed in one dimension as CF time.  What we (USGS) are going to do with our burst data (shaped as [time, sample]) in xarray will be a work in progress.  CF time has some idiosyncrasies.  It is best expressed as an integer.  You don't want it rounding down a float or you will be seeing gaps and shifts in time (that drove me crazy and this explains why).  So use the time unit that expresses the smallest increment of time the data.  1 Hz sampling?  That's seconds.  Don't use fractions of julian days or hours, etc.  Days are a particular problem.   Which calendar and start date are you referring to in days?  So, seconds, milliseconds and smaller are safe bets, minutes, only if your time interval is in whole minutes.  Sure, those can run up to big numbers, so use long integers to define your time variables.
See also:  https://github.com/mmartini-usgs/MartiniStuff/wiki/Time-hell

### nuances of finding information for a variable
For instance, `_FillValue`, which is not an attribute, it is part of the encoding.  For example:
```
ds[variable_name].attrs
# returns
{'long_name': 'Corrected pressure',
 'units': 'dbar',
 'epic_code': 1,
 'height_depth_units': 'm',
 'initial_instrument_height': 0.42,
 'serial_number': '55025',
 'name': 'Pac',
 'note': 'Corrected for variations in atmospheric pressure using data from nearby met station (F0901 and D9542).',
 'minimum': -0.1480769497046861,
 'maximum': 3.4245977711663933}

# and as a dict can access individual elements by
ds[variable_name].encoding['serial_number']

ds[variable_name].encoding
# returns
{'source': 'D:\\data\\NRPP\\CACO\\1123\\1123D\\Dwave_55025\\1123Ddwb-calCF.nc',
 'original_shape': (2931, 4096),
 'dtype': dtype('float32'),
 '_FillValue': 1e+35}

# and as a dict can access individual elements by
ds[variable_name].encoding['_FillValue']

```

### decoding CF time
We are in the future moving to CF conventions, and thus, CF time.  Beware that to decode CF time correctly when opening a netCDF file with xarray, you must use use_cftime.  Recommended is this if both time types are present in the file:
```
vars2omit = {'EPIC_time', 'EPIC_time2'}
ds = xr.open_dataset(ncFile, decode_times=True, use_cftime=True, 
                     drop_variables=vars2omit)
```

### EPIC time
Most of our data still follow PMEL EPIC conventions (and we do convert to CF, that is another topic).  These data have time as time (Julian day) and time2 (milliseconds from the start of the day).  Xarray does not like this and you need to open the dataset as decode_times = False.  Then read time and time2 and convert to CF.  In stglib (https://github.com/dnowacki-usgs/stglib) there is epic_to_cf_time and epic_to_datetime to help with these time issues.

### 2D time  
A lot of our data has time as 2D because we have burst data and need explicit time stamps for each sample in a burst, we cannot assume the instrument was infallible.  Indeed, we have data with gaps, and need to know where in time these gaps are.  This is a problem for xarray, as it does not allow time to have two dimensions.  If you want to work with this data in python, open it as a netCDF4 dataset.  Stay tuned.

### Encoding for netCDF4 files 

Update: I learned more about encoding and wrote this instead

```
def check_FillValue_encoding(ds):
    # restore encoding to what it needs to be for EPIC and CF compliance
    # input
    # ds = xarray Dataset whose variables' encoding will be examined for the correct _FillValue
    # output 
    # ds = Dataset with corrected encoding
    # encoding_dict = encoding that can be used with to_netcdf
    encoding_dict = {}
    
    for var in ds.variables.items():
        encoding_dict[var[0]] = ds[var[0]].encoding
        
        # is it a coordinate?
        if var[0] in ds.coords:
            # coordinates do not have a _FillValue
            if '_FillValue' in var[1].encoding:
                encoding_dict[var[0]]['_FillValue'] = False
        else:
            # _FillValue cannot be NaN and must match the data type
            # so just make sure it matches the data type.
            # xarray changes ints to floats, not sure why yet
            if ('_FillValue' in var[1].encoding):
                if np.isnan(var[1].encoding['_FillValue']):
                    print('NaN found in _FillValue, correcting')
                    
                if var[1].encoding['dtype'] in {'float32','float64'}:
                    var[1].encoding['_FillValue'] = 1E35
                    encoding_dict[var[0]]['_FillValue'] = 1E35
                elif var[1].encoding['dtype'] in {'int32','int64'}:
                    var[1].encoding['_FillValue'] = 32768
                    encoding_dict[var[0]]['_FillValue'] = 32768
            
    return ds, encoding_dict
```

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

### Merging datasets
Inherited from Pandas, merging is very handy.  Given a list of xarray datasets, with similarly defined time and variables, this is all the code you need to knit them together `one_ds = xarray.merge(ds_list)`.  Where the output is intended to be netCDF and CF with global attributes though, those attributes are not brought along to the final dataset.  So instead:
```
global_attributes = {'attr1': info1, 'attr2': info2}
ds_list = []

for ds in list_of_datasets:
    ds.attrs = global_attributes
    ds_list.append(ds)

all_ds = xarray.merge(ds_list)
all_ds.attrs = global_attributes
all_ds.to_netcdf(output_file)
```

### Chunking
Turning on chunking enables the dask back end of xarray and causes things NOT to be loaded entirely into memory.  Be careful how you specify your chunks:
https://stackoverflow.com/questions/46003802/indexerror-size-of-data-array-does-not-conform-to-slice/59709738#59709738
    


