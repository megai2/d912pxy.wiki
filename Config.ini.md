TODO: Cleanup. 

A default config file will be recreated should no config file be found.

## **[Pooling]**

**upload_alloc_step** : Valid values are from 0(will use different algorithm) to 1024. If you are experiencing gameplay hangs try lowering this value.

**upload_limits** : Limits in Hex. Increasing these values will increase memory usage.

**vstream_limits** : Limits in Hex. Increasing these values will increase memory usage.

**surface_limits** : Increasing this value will increase memory usage.

**lifetime** : Lifetime is time object holded in memory before deletion. Increasing this value will increase memory usage.


## **[cleanup]**

**period** : Cleanup period is time between cleanups. Increasing this value will increase memory usage.

**subsleep** : 

## Notes

Each section in the limits are a number of resources with specific size that are not deleted when they are not used.

L00 = do not warm up pools, delete objects with delay

L10 = warm up pools, delete objects with delay

L01 = do not warm up pools, delete objects instantly

The first 0 in surface_limits corresponds to objects deletion (I'm not really sure what Megai was referring to here.)






