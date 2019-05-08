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

# **[pooling]**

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

### **upload_limits** 

Pooling limits for upload objects. 

**Default**: 0x0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 L00

**Valid values**: 

String formatted as:
```0xXXXX YYYY .... LZW```

where

XXXX - amount of objects in hex with memory category 0 that will persist after deletion

YYYY - same as XXXX but for memory category 1, etc

memory category 0 - 65kb sized objects

memory category 1 - 65kb*2 sized objects, etc.

Z - pool warm up, if 1, will create objects in every memory category, according to perisistency config, on startup instead of on API demand.

W - overflow object deletion config, if 1, will remove non persistent objects instantly on post-frame cleanup, otherwise collect objects in delayed cleanup thread.

**Comment**: 

Upload objects are created for every CPU to GPU memory transfers.

DX12 object creation and memory allocation is slow thing, that is why d912pxy tries to keep objects in memory for some period of time.

Default configuration will never keep objects in memory for whole run, instead it will collect them on GC thread for removal after some period.

Changing this config line you can force some objects to persist thru whole game run, ultimately cutting object creation/memory allocation and object deletion/memory deallocation times.

Giving fact that gw2 creates, deletes many many objects and also uploads big amount of data to gpu in realtime, this setting can be very impactfull on camera pan / dynamic object scenes.

Increasing peristent objects amounts will increase RAM and VRAM usage!

Please note, there is no memory limit checking inside of d912pxy, so setting this setting to high can create unwanted memory swapping!

***

### **vstream_limits** 

Pooling limits for vstream objects

**Default**: 0x0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 L00

**Valid values**: 

String formatted as:
```0xXXXX YYYY .... LZW```

where

XXXX - amount of objects in hex with memory category 0 that will persist after deletion

YYYY - same as XXXX but for memory category 1, etc

memory category 0 - 65kb sized objects

memory category 1 - 65kb*2 sized objects, etc.

Z - pool warm up, if 1, will create objects in every memory category, according to perisistency config, on startup instead of on API demand.

W - overflow object deletion config, if 1, will remove non persistent objects instantly on post-frame cleanup, otherwise collect objects in delayed cleanup thread.

**Comment**: 

Almost the same option as "upload_limits" but for vstream objects.

vstream objects are index buffers and vertex buffers.

While gw2 uses some buffer caching, this is not 100% working approach as many of that buffers are destroyed/created on interframe.

Increasing persistency limit on this objects will help on camera pan and heavy dynamic scenes.

Increasing peristent objects amounts will increase RAM and VRAM usage!

Please note, there is no memory limit checking inside of d912pxy, so setting this setting to high can create unwanted memory swapping!

***

### **surface_limits** 

Pooling limits for surfaces

**Default**: 00000

**Valid values**: 

String formatted as:
"WXXXX" in hex

W - same as W in other limit config entris
XXXX - amount of presistent objects for every width-height-format-mipLevels-rt/ds "keyed" surface

**Comment**: 

This option works in same manner as other limits, but have a little difference.

Game are using many surfaces with different width, height, format, mip levels and even types.

This creates big amount of unique groups that can't be that easy categorized to make config string.

Instead of per group config, this config is global for all surface pooling groups!

Due to surface object sizes (from 1x1x1bpp to 1024*1024*32bpp) changing this config option 

**WILL GREATLY INCREASE VRAM AND RAM USAGE WHILE ULTIMATELY REDUCING FRAME STUTTER & LAG** 

**DO NOT TOUCH THIS IF YOU HAVE LESS THEN 16 GB RAM / 4-8 GB VRAM**

***

### **lifetime** 

Time in ms object holded in memory before deletion.

**Default**: 10000

**Valid values**: 0-INF

**Comment**:

Increasing this will keep objects in memory for longer periods after deletion, increasing memory usage but lowering object recreation lag
Decreasing this will increase object recreation lag and reduce memory usage.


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




