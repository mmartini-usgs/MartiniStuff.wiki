Python has a bazillion ways to deal with time.  That is the problem.

### Use case 1:  getting EPIC time and CF time to play together on the same time axis

Because some day you will want to do this, and you will want it in datetime so that you can use, say hvplot.  You will also need to have your times straight to catch subtle time issues.

For the CF file, decode_times+decode_cf are not helpful.  Details are here: https://gist.github.com/mmartini-usgs/6d6ebd5dab437928b20b25b0b143c0cf
```
puv = xr.open_dataset(data_path+puv_file, decode_times=False)
print('puv time units {}'.format(puv['time'].units))
buf = puv['time'].units.split()
t0 = datetime.datetime.strptime(buf[2]+' '+buf[3], '%Y-%m-%d %H:%M:%S.%f')
dt = pd.to_timedelta(puv['time'][:].values,unit='s')
puv_t = t0+dt
print(puv_t[0])
print(type(puv_t[0]))
```

For the EPIC file, with time, time2, where epic_to_datetime can be found here:  https://github.com/dnowacki-usgs/stglib
```
wmn = xr.open_dataset(data_path+wavesmon_file, decode_times=False)
print('wmn time units {}'.format(wmn['time'].units))
print(type(wmn['time'][0].values))
print(wmn['time'][0].values)
wmn_t = epic_to_datetime(wmn['time'][:].values,wmn['time2'][:].values)
print(wmn_t[0])
print(type(wmn_t[0]))
```