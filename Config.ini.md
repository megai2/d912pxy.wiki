TODO: Cleanup. Right now this is mostly just a loose collection of notes on the quickly changing config file.

A default config file will be recreated should no config file be found.

Currently missing config entries **will not** be auto-added. Recommend you move your current config and let a new config be created. Then go in and adjust back to your liking.

## **[Pooling]**

**upload_alloc_step** 

Size of memory region in megabytes allocated for upload objects to feed from.
Valid values are 0-1024. Use default 0 or config according to your hardware. If you experience small hitches, try lowering this value.

**upload_limits** 

Pooling limits for upload objects. 

Format is:
```0xXXXX YYYY .... LZW```

XXXX - amount of objects in hex with memory category 0 that will persist after deletion

YYYY - same as XXXX but for memory category 1, etc

memory category 0 - 65kb sized objects

memory category 1 - 65kb*2 sized objects, etc.

Z - pool warmup, if 1, will create objects in every memory category, according to perisistency config, on startup instead of on API demand.

W - overflow object deletion config, if 1, will remove non persistent objects instantly on post-frame cleanup, otherwise collect objects in delayed cleanup thread.

**vstream_limits** 

Same as upload_limits but for vertex/index buffers.

**surface_limits** 

Format: WXXXX in hex

W - same as W in other limit config entris

XXXX - amount of presistent objects for every W-H-FMT-MIPS "keyed" surface

**lifetime** : Lifetime is time object holded in memory before deletion. Increasing this value will increase memory usage.


## **[cleanup]**

**period** : Cleanup period is time between cleanups. Increasing this value will increase memory usage.

**subsleep** : Time to wait after object deletion.


## **[samplers]**
**min_lod** : Default is 0. Sets minimum texture MIP level to use.

## **[sdb]**
Shader database configuration (fixes some incomplete single shot renders)

**keep_pairs**: If 1 - keep shader pairs after original shader deletion

**use_pso_precompile**: 1 - allow to save shader pair pso mappings at runtime, 2 - allow to load & precompile pso for saved shader pairs at startup, 3 - both

**use_pso_key_cache**: 1 - allow read pso key cache at startup, 2 - allow write pso key cache at runtime, 3 - allow rw

## **[replay]** 
Replay mechanism configuration

**mt**: 1 - use mulithreaded replay; 0 - use passthru replay

**threads**: amount of threads used to perform replay operations, 4 is max

r208+:

## **[mt]**

```
r208+
replay=1
replay_threads=1
vstream_ctor=1 <= new one, will offload constructors to upload thread if 1
surface_ctor=1 <= same but for textures
```




## **[upload]** 

**tex_async**: max length of async texture load queue. 0 to disable. Range of 5-10 suggested.

## Notes

TODO arrange this nicely 




