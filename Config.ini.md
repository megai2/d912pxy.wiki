TODO: Cleanup. Right now this is mostly just a loose collection of notes on the quickly changing config file.

A default config file will be recreated should no config file be found.

Currently missing config entries **will not** be auto-added. Recommend you move your current config and let a new config be created. Then go in and adjust back to your liking.

## **[Pooling]**

**upload_alloc_step** : Valid values are from 0(will use different algorithm) to 1024. The performance impact of this value will vary greatly depending on your personal hardware configuration. Try different values (1-1024) or leave at 0.

**upload_limits** : Limits in Hex. Increasing these values will increase memory usage.

**vstream_limits** : Limits in Hex. Increasing these values will increase memory usage.

**surface_limits** : Increasing this value will increase memory usage.

**lifetime** : Lifetime is time object holded in memory before deletion. Increasing this value will increase memory usage.


## **[cleanup]**

**period** : Cleanup period is time between cleanups. Increasing this value will increase memory usage.

**subsleep** : 


## **[samplers]**
**min_lod=0** : Default is 0

## **[sdb]**
PSO cache (fixes some incomplete single shot renders)

**keep_pairs**=1

**use_pso_precompile**=3

**use_pso_key_cache**=3

## **[replay]** 
Draw list construction performed on multiple threads.

**mt**=1

**threads**=4 : Max is 4.


## Notes

Each section in the limits are a number of resources with specific size that are not deleted when they are not used.

L00 = do not warm up pools, delete objects with delay

L10 = warm up pools, delete objects with delay

L01 = do not warm up pools, delete objects instantly

The first 0 in surface_limits corresponds to objects deletion (I'm not really sure what Megai was referring to here.)






