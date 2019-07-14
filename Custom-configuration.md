You can custom configure d912pxy by editing d912pxy/config.ini file after first d912pxy run.

A default config file will be recreated should no config file be found.

Currently missing config entries **will not** be auto-added. Recommend you move your current config and let a new config be created. Then go in and adjust back to your liking.

There are several sections in that file:

1. [**pooling**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#pooling) 
1. [**samplers**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#samplers) 
1. [**cleanup**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#cleanup) 
1. [**sdb**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#sdb) 
1. [**replay**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#replay) 
1. [**mt**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#mt) 
1. [**log**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#log) 
1. [**upload**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#upload) 
1. [**misc**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#misc) 
1. [**compat**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#compat) 
1. [**vfs**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#vfs) 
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

### **upload_limit** 

Amount of memory in megabytes that upload pool will not unload

**Default**: 128

**Valid values**: 0 - 2xVRAM

**Comment**: 

Upload objects are created for every CPU to GPU memory transfers.

DX12 object creation and memory allocation is slow thing, that is why d912pxy tries to keep objects in memory for some period of time.

Default configuration will never keep many objects in memory for whole run, instead it will collect them on GC thread for removal after some period.

Changing this config line you can force some objects to persist thru whole game run, ultimately cutting object creation/memory allocation and object deletion/memory deallocation times.

Giving fact that gw2 creates, deletes many many objects and also uploads big amount of data to gpu in realtime, this setting can be very impactfull on camera pan / dynamic object scenes.

Increasing peristent objects amounts will increase RAM and VRAM usage!

Please note, there is no memory limit checking inside of d912pxy, so setting this too high can create unwanted memory swapping!

***
### **vstream_alloc_step** 

Size of memory region in megabytes allocated for vertex stream objects to feed from.

**Default**: 16

**Valid values**: 0-1024. 

**Comment**: 

Use default or config according to your hardware. 

If you experience small hitches, try lowering this value. 

Very high values (>256) can negatively affect performance.

Setting this to 0 will increase RAM and VRAM commitement.

***

### **vstream_limit** 

Amount of memory in megabytes that vstream pool will not unload

**Default**: 256

**Valid values**: 0 - VRAM

**Comment**: 

Almost the same option as "upload_limit" but for vstream objects.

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

***

### **host_va_reserve** 

Amount of virtual address space reserved for vstream/surface CPU side copy in 2^X bytes

**Default**: 37

**Valid values**: 35-63

**Comment**:

Every vstream and surface object(texture) will take memory from that reserved virtual address space.

Change this if you encounter out of memory crashes related to VA tables, while having unused RAM space.

***

# **[samplers]**

Configuraion on texture samplers

### **min_lod** 

Minimum texture MIP level to use.

**Default**: 0

**Valid values**: 0-INF

**Comment**: 

Higher this setting, lower resolution of textures are seen on screen.

Settting to high value will eleminate texture lookup to single value making things look like in cheap mobile game.

This also make texture lookup very cheap, lowering GPU usage.

# **[cleanup]**

Defines behaivour of cleanup thread

### **period** 

Time between cleanup runs.

**Default**: 10000

**Valid values**: 0-INF

**Comment**: 

Increasing this will help to keep some objects alive for more time increasing RAM usage and reducing recreation lag and also reduce some CPU usage.

Decreacing will increase CPU usage, reduce RAM usage and increase recreation lag.

***

### **subsleep** 

Time to wait after object deletion. 

**Default**: 250

**Valid values**: 0-INF

**Comment**: 

This is the time to wait between serial object deletion to fight off batch-like deconstruction that create lots of lag.

Very high values (>1000), and very low values (<50), can negatively affect performance. 

Setting too high can create endless cleanup loop that will greatly reduce performance!

# **[sdb]**

Shader database configuration

### **keep_pairs** 

Keep or delete unused shader pairs

**Default**: 1

**Valid values**: 0-1

**Comment**: 

If 1 - keep shader pairs after original shader deletion.

If 0 - delete them.

Keeping shader pairs helps on rare lag spike(gw2::device_uncache) but ends in increase of RAM/VRAM usage on long game runs
Also needed for PSO precompile feature.

***

### **use_pso_precompile**

How to use PSO precompilation

**Default**: 0

**Valid values**: 0-3

**Comment**: 

Will not work without keep_pairs=1 and use_pso_key_cache=1 or 3

```
0 - disable
1 - allow to save shader pair pso mappings at runtime
2 - allow to load & precompile pso for saved shader pairs at startup
3 - both
```

PSO precompile data are saved to d912pxy/pck/pso_precompile.pck

**pso_precompile.pck data are dependent on pso_cache.pck data, do not replace/change pso_cache.pck if you generated pso_precompile.pck, delete both if you need it**

This will increase memory usage from startup. 

Keeping running game with 1 or 3 will keep increasing amount of PSO to precompile, i.e. increasing RAM/VRAM usage more and more.

Suggest running 3 for some time and then setting this to 2.

***

### **use_pso_key_cache**

How to cache PSO keys

**Default**: 0

**Valid values**: 0-3

**Comment**: 

```
0 - disable
1 - allow read pso key cache at startup
2 - allow write pso key cache at runtime
3 - allow rw
```

PSO keys are saved to d912pxy/pck/pso_cache.pck

**pso_precompile.pck data are dependent on pso_cache.pck data, do not replace/change pso_cache.pck if you generated pso_precompile.pck, delete both if you need it**

This will increase memory usage from startup.

Keeping running game with 2 or 3 will keep increasing amount of PSO keys, i.e. increasing RAM usage more and more.

Suggest running 3 for some time and then setting this to 1.

***

### **allow_pp_suffix**

Allow HLSL recompiler to use pp suffix

**Default**: 1

**Valid values**: 0-1

**Comment**: 

Helps with debugging shaders. Default is 1

***

### **enable_profiling** 

Enables shader profiling mode to be used for draw calls

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Set 1 to write shader profiles.

Shader profiles define HLSL recompilation result.

Read more here: https://github.com/megai2/d912pxy/wiki/HLSL-recompilation-and-loading#shader-profiles

Please note - new shader profiles are not used until shader cache is cleared.

***

### **force_unused_regs** 

Forces HLSL recompiler to define unused registers

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 1 will define unused registers in shader IO signatures. 

This can create slowdown, but also can help with some register ordering without using realtime checks.

This will take effect only after shader cache cleanup.

***

### **allow_realtime_checks** 

Defines how to handle DX9 shader binding realtime checks

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 1 will enable realtime checks making every PSO-VS-PS triplet checked for compatibility in realtime.

This "checking" will generate big amount of derived HLSL code, on one side fixing some wrongly/non-clear defined shader IO signatures.

On other side d912pxy will use more VRAM,RAM, disk space and more CPU time will be spend on recompilation (more load-ins).

Set this to 1 if you see missing geometry on permanent (funny, but you actually don't see geometry).
Clear shader cache fully before running with this option setted to 1.

***

### **nan_guard_flag** 

Defines how to handle DX9 NaN behaivour

**Default**: 41

**Valid values**: 0-63

**Comment**: 

This is bitfield defining a number of flags for HLSL recompiler.

```
Bit 0 - if set will prevent RCP opcode returning INF in VS
Bit 1 - if set will prevent RSQ opcode returning INF in VS
Bit 2 - if set will cull vertexes with NaN position
Bit 3 - if set will prevent RCP opcode returning INF in PS
Bit 4 - if set will prevent RSQ opcode returning INF in PS
Bit 5 - if set will ignore pixels with NaN color
```

This will take effect only after shader cache cleanup.

***

### **srgb_alphatest_flag** 

Defines how to handle DX9 alphatest and sRGB write/read states

**Default**: 0

**Valid values**: 0-15

**Comment**: 

This is bitfield defining a number of flags for HLSL recompiler.

```
Bit 0 - if set will force add sRGB write check on all PS
Bit 1 - if set will force add sRGB read check on all texture lookups
Bit 2 - if set will force add alphatest check on all PS
Bit 3 - if set will allow to read sRGB write state on sRGB write pass
```

This will take effect only after shader cache cleanup.

***

# **[replay]**

Replay feature configuration

### **replay**

Replay mt behaivour config

**Default**: 1

**Valid values**: 0-1

**Comment**: 

1 - Use mulithreaded replay

0 - use passthru replay (currently not working, can be enabled only in compile time)

Setting 0 will reduce RAM and CPU usage but increase overall API overhead on render thread.

***

### **replay_threads**

Amount of replay threads

**Default**: 1

**Valid values**: 1-4

**Comment**: 

Amount of threads used to perform replay operations, 4 is max.
Mostly helps to increase max FPS on small draw call amounts per frame.(low gfx settings)
Also helps to parallelize load on low single core CPUs.

***

### **items_per_batch**

Amount of replay items per draw call

**Default**: 100

**Valid values**: from ~10 to how much your RAM can handle

**Comment**: 

Amount of replay commands allocated per 1 draw call.

If set lower than average replay commands needed for game, expect crashes.

If set higher expect more RAM used flat.

***

# **[mt]**

Various multithreading related features configuration

### **vstream_ctor**

Vstream constructor offload

**Default**: 0

**Valid values**: 0-1

**Comment**:

Offload constructors to upload thread if 1

Will help to snag some lag time from render thread.(~3ms spikes)

***

### **surface_ctor**

Surface constructor offload

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Offload surface construction of textures to upload thread if 1

Will help to snag some lag time from render thread .(~8-37ms spikes)

***

# **[log]**

### **p7config**

P7 init string

**Default**: /P7.Pool=32768 /P7.Sink=FileBin

**Valid values**: http://baical.net/p7.html look for manual on init string

**Comment**: 

Used on debug, Release_pp, Release_d builds. 

By default will save logs to p7logs dir.

Cutting FileBin part will redirect log to active localhost p7 logserver.

***

### **perf_graph**

Enable FPS vs draw calls graph saving on exit

**Default**: 0

**Valid values**: 0-1

**Comment**: 

0 - disable graph collection & save

1 - enable it, will be saved in performance_graph.png

***

### **dbg_mem_mgr_save_new_caller**

Allow memory manager to save operator new callers

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Debug build only high overhead setting, use for memory problems troubleshooting.

***

### **enable_veh**

Defines vectored exception handler usage

**Default**: 1

**Valid values**: 0-1

**Comment**: 

Set to 0 if you want to supress debug/crash messages output to crash.txt

As write to crash.txt is unbuffered this will help with performance if you see many messages in crash.txt.

Do not report crashes with this option set to 0!

***

### **load_rdoc**

Allows d912pxy to load RenderDoc

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 1 will make d912pxy try to load renderdoc.dll on startup.
Use this for debug purposes.

***

# **[upload]** 

Upload threads configuration

### **tex_async**

Async texture upload queue

**Default**: 0

**Valid values**: 0-INF

**Comment**:

Max length of async texture load queue. 0 to disable. 

When > 0 will keep textures on upload queue if frame is rendered before that queue is empty.

Range of 5-10 is somewhat recommended.

Setting too high can create memory trashing if CPU can't keep with upload requests from game.

# **[misc]**

Various settings without category

### **gpu_timeout**

GPU execute timeout time in ms

**Default**: 5000

**Valid values**: 0-INF

**Comment**: 

Windows DXGI can lockup system videofeed (it is 2019, welcome to the club!), so d912pxy have tracking and reset algorithm on this behaivor.

This can false trigger if something like RenderDoc is capturing frame.

Or this can false trigger if your GPU can't handle frame (by default if you have 0.2 FPS)

Setting this too low will increace false trigger possibility, setting this too high will increase lag on fullscreen focus switch while preventing false triggers.

***

### **dx_debug**

Enable DX12 debug runtime

**Default**: 0

**Valid values**: 0-1

**Comment**: 

If 1 will load debug runtime of DX12 and DXGI allowing to record/debug various error/info messages

Do not set 1 for normal usage as it will increase CPU, RAM, VRAM, GPU usage and API overhead greatly!

***

### **use_dx9**

Use internal DX9 proxy to record DX9 performance graph

**Default**: 0

**Valid values**: 0-1

**Comment**: 

If 1 will run in dx9 mode but record FPS vs draw calls graph and save it to performance_graph_dx9.png

***

### **draw_up_buffer_length**

Defines length of draw up call underlying buffer length

**Default**: FFFF

**Valid values**: FFFF to 256 MB

Set this higher if draw up buffer is overflowed

***

# **[compat]**

Various compatibility settings

### **occlusion**

Defines how occlusion query are executed.

**Default**: 0

**Valid values**: 0-3

**Comment**: 

If 1 will not execute query and return 1 on all query results

If 0 will not execute query and return 0 on all query results

If 2 or 3 will execute query. 

Query execution will create big amount of pipeline stalls, i.e. max FPS will drop by huge amounts!

***

### **clear**

Defines how render target and depth/stencil surfaces are cleared

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 0 will perform passthru call to dx12 - low CPU overhead, probably GPU stalls

Setting 1 will perform draw call based emulated surface clear - more CPU overhead, less GPU stalls

Try set this to 1 if you see unnatural GPU load.

***

### **cpu_api_reduction**

Manages extra CPU based graphics API calls reduction

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 0 will make some calls be passed to dx12 directly without extra checks

Setting 1 will add CPU based checks prior to passing calls to dx12

0 - lower CPU overhead, higher GPU overhead

1 - higher CPU overhead, lower GPU overhead

This option have meaning only if application API stream is bloated with reduntant calls

***

### **batch_commit**

Defines what type of draw call submission will be used

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 0 will use default pass-thru like submission

Setting 1 will use more CPU hungry state-checking submission

Use 1 if you see instancing overdraw / wrong geometry

***

### **omrt_viewport_reset**

Enables additional viewport reset on render target switch

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 0 will not perform viewport reset on render target switch

Setting 1 will perform that reset

Viewport reset on render target switch is default DX9 behaivour, 

but some applications always set viewport on render target switch by their own code.

***

# ***[vfs]***

### **root**

Defines vfs root path

**Default**: ./d912pxy/pck

**Valid values**: any valid path

**Comment**: 

Change it if you want to keep pck files somewhere else or to load them from other path.

***

### **memcache_mask**

**Default**: 6F

**Valid values**: any hex value

**Comment**: 

Mask to define which pck files should be memcached on startup

Bits to pck list:

0x1 - shader_cso

0x2 - shader_profiles

0x4 - pso_cache

0x8 - pso_precompile

0x10 - shader_sources

0x20 - derived_cso_vs

0x40 - derived_cso_ps

***

# ***[end]***

Marks end of config file, do not touch this section.








