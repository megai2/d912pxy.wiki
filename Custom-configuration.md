You can custom configure d912pxy by editing d912pxy/config.ini file after first d912pxy run.

A default config file will be recreated should no config file be found.

Currently missing config entries **will not** be auto-added. Recommend you move your current config and let a new config be created. Then go in and adjust back to your liking.

There are several sections in that file:

1. [**pooling**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#pooling) 
1. [**samplers**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#samplers) 
1. [**cleanup**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#cleanup) 
1. [**sdb**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#sdb) 
1. [**mt**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#mt) 
1. [**log**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#log) 
1. [**upload**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#upload) 
1. [**misc**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#misc) 
1. [**query**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#query) 
1. [**end**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#end) 

## **[Pooling]**

Configures pooling mechanism limitations and behaivor

### **upload_alloc_step** 

Size of memory region in megabytes allocated for upload objects to feed from.

**Default**: 16

**Valid values**: 0-1024. 

**Comment**: 

Use default or config according to your hardware. 

If you experience small hitches, try lowering this value. 

Very high values (>256) can negatively affect performance.

Setting this to 0 will increase RAM and VRAM commitement.

***

**upload_limits** 

Pooling limits for upload objects. 

Format is:
```0xXXXX YYYY .... LZW```

XXXX - amount of objects in hex with memory category 0 that will persist after deletion

YYYY - same as XXXX but for memory category 1, etc

memory category 0 - 65kb sized objects

memory category 1 - 65kb*2 sized objects, etc.

Z - pool warm up, if 1, will create objects in every memory category, according to perisistency config, on startup instead of on API demand.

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

**subsleep** : Time to wait after object deletion. Very high values (>1000), and very low values (<50), can negatively affect performance. Default is 250


## **[samplers]**
**min_lod** : Default is 0. Sets minimum texture MIP level to use.

## **[sdb]**
Shader database configuration (fixes some incomplete single shot renders).

**keep_pairs**: If 1 - keep shader pairs after original shader deletion

**use_pso_precompile**: 0 - disable, 1 - allow to save shader pair pso mappings at runtime, 2 - allow to load & precompile pso for saved shader pairs at startup, 3 - both. This will increase memory usage.

**use_pso_key_cache**: 0 - disable, 1 - allow read pso key cache at startup, 2 - allow write pso key cache at runtime, 3 - allow rw. This will increase memory usage.

**allow_pp_suffix**: Helps with debugging shaders. Default is 1

## **[mt]**

**replay**: 1- Use mulithreaded replay; 0 - use passthru replay

**replay_threads**: Amount of threads used to perform replay operations, 4 is max

**vstream_ctor**: Offload constructors to upload thread if 1

**surface_ctor**: Offload textures to upload thread if 1

## **[upload]** 

**tex_async**: Max length of async texture load queue. 0 to disable. Range of 5-10.

## Notes

TODO arrange this nicely 




