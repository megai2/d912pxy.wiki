You can custom configure d912pxy by editing the "(...)/d912pxy/config.ini" file after the first time d912pxy is run.

A default config file will be recreated should no config file be found.

Currently missing config entries **will not** be auto-added. It is recommended you move your current config and let a new config be created. Then go in and adjust back to your liking.

There are several sections in that file:

1. [**pooling**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#pooling) 
1. [**samplers**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#samplers) 
1. [**cleanup**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#cleanup) 
1. [**sdb**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#sdb) 
1. [**replay**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#replay) 
1. [**mt**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#mt) 
1. [**log**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#log) 
1. [**upload**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#upload) 
1. [**batching**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#batching) 
1. [**misc**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#misc) 
1. [**compat**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#compat) 
1. [**vfs**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#vfs) 
1. [**extras**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#extras) 
1. [**end**](https://github.com/megai2/d912pxy/wiki/Custom-configuration#end) 

# **[pooling]**

Configures pooling mechanism limitations and behaivor

### **upload_alloc_step** 

Size of memory region in megabytes allocated for upload objects to feed from.

**Default**: 16

**Valid values**: 0-1024. 

**Comment**: 

Use default or configure according to your hardware. 

If you experience small hitches, try lowering this value. 

Very high values (>256) can negatively affect performance.

Setting this to 0 will increase RAM and VRAM commitement.

***

### **upload_limit** 

Amount of memory in megabytes that the upload pool will not unload

**Default**: 128

**Valid values**: 0 - 2xVRAM

**Comment**: 

Upload objects are created for every CPU to GPU memory transfers.

DX12 object creation and memory allocation is slow, that is why d912pxy tries to keep objects in memory for some period of time.

Default configuration will never keep many objects in memory for whole run. Instead it will collect them on a GC thread for removal after some time.

Changing this config line you can force some objects to persist throughout the whole session, ultimately cutting object creation/memory allocation and object deletion/memory deallocation times.

Given the fact that gw2 creates, deletes many objects and uploads big amounts of data to gpu in realtime, this setting can be very impactful on camera pan / dynamic object scenes.

Increasing peristent object amounts will increase RAM and VRAM usage!

Please note, there is no memory limit checking inside of d912pxy, setting this too high can create unwanted memory swapping!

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

Amount of memory in megabytes that the vstream pool will not unload

**Default**: 256

**Valid values**: 0 - VRAM

**Comment**: 

Almost the same option as "upload_limit" but for vstream objects.

vstream objects are index buffers and vertex buffers.

While gw2 uses some buffer caching, this is not an optimal approach as many of those buffers are destroyed/created on interframe.

Increasing persistency limit on this objects will help on camera pan and heavy dynamic scenes.

Increasing peristent objects amounts will increase RAM and VRAM usage!

Please note, there is no memory limit checking inside of d912pxy, setting this setting to high can create unwanted memory swapping!

***

### **surface_alloc_step** 

Size of memory region in megabytes allocated for texture objects to feed from.

**Default**: 0

**Valid values**: 0-1024. 

**Comment**: 

If setted above 0 heavy memory fragmentation trashing occurs, don't use it!

***


### **surface_limits** 

Pooling limits for surfaces

**Default**: 00000

**Valid values**: 

String formatted as:
"WXXXX" in hex

W - same as W in other limit config entries

XXXX - amount of presistent objects for every width-height-format-mipLevels-rt/ds "keyed" surface

**Comment**: 

This option works in same manner as other limits, but has a slight difference.

Games use many surfaces with different width, height, format, mip levels and even types.

This creates big amounts of unique groups that can't be easily categorized to make a config string.

Instead of per group config, this config is global for all surface pooling groups!

Due to surface object sizes (from 1x1x1bpp to 1024\*1024\*32bpp) changing this config option: 

**WILL GREATLY INCREASE VRAM AND RAM USAGE WHILE ULTIMATELY REDUCING FRAME STUTTER & LAG**

**DO NOT TOUCH THIS IF YOU HAVE LESS THEN 16 GB RAM / 4-8 GB VRAM**

***

### **lifetime** 

Time in ms an object is held in memory before deletion.

**Default**: 10000

**Valid values**: 0-INF

**Comment**:

Increasing this will keep objects in memory for longer periods after moment they put in GC queue, increasing memory usage but lowering object recreation lag.
Decreasing this will increase object recreation lag and reduce memory usage.

***

### **host_va_reserve** 

Amount of virtual address space reserved for vstream/surface CPU side copy in 2^X bytes

**Default**: 37

**Valid values**: 35-63

**Comment**:

Every vstream and surface object(texture) will take memory from that reserved virtual address space.

Change this if you encounter "out of memory" crashes related to VA tables, while there was still unused RAM.

***

### **keep_resident** 

Controls pooled object residency rules

**Default**: 0

**Valid values**: 0-1

**Comment**:

If set to 0 and object in pool is released, but not deleted, it will be marked for unload from VRAM.

If set to 1, it will not be marked for unload.

Setting 1 will increace VRAM usage, but reduce some stuttering on high enough VRAM usage levels.

Setting 0 will decreace VRAM usage, but add some stuttering when VRAM usage is more than GPU driver wants to keep game at.

Also setting 1 and having less VRAM than game will use, will cause crash due to out of memory.

***

# **[samplers]**

Configuraion on texture samplers

### **min_lod** 

Minimum texture MIP level to use.

**Default**: 0

**Valid values**: 0-INF

**Comment**: 

The higher this setting, the lower the resolution of textures seen on screen.

Settting this to a high value will reduce texture lookup to a single value making things look a lot blurrier (like a cheap mobile game.)

This will also make texture lookup less resource heavy, lowering GPU usage.

# **[cleanup]**

Defines behaivour of the cleanup thread

### **period** 

Time between cleanup runs.

**Default**: 10000

**Valid values**: 0-INF

**Comment**: 

Increasing this will help to keep some objects in GC queue for more time increasing RAM usage, reducing recreation lag and also reducing CPU usage.

Decreasing will increase CPU usage and reduce RAM usage but increase recreation lag.

***

### **subsleep** 

Time to wait after object deletion. 

**Default**: 250

**Valid values**: 0-INF

**Comment**: 

This is the time to wait between object deletions to fight off batch-like deconstruction that create lots of lag.

Very high values (>1000), and very low values (<50), can negatively affect performance. 

Setting too high can create an endless cleanup loop that will greatly reduce performance!

***

### **soft_limit** 

Amout of objects in GC queue to trigger no-subsleep cleanups

**Default**: 3000

**Valid values**: 0-INF

**Comment**: 

When GC queue fills up to amount of objecs specified in this setting

GC will stop performing waits after object deletion, using more CPU time

but clearing memory faster

Increasing this value will increase RAM and VRAM usage, and lower CPU based stutters

Lowering this value will decrease RAM and VRAM usage, and induce CPU based stutters

***

### **hard_limit** 

Amout of objects in GC queue to trigger forced cleanups

**Default**: 4000

**Valid values**: 0-INF

**Comment**: 

Same as soft_limit, but triggers forced cleanups

Forced cleanup ignores object lifetime and delete it right now without any waits

Increasing this value will increase RAM and VRAM usage, and lower CPU based stutters

Lowering this value will decrease RAM and VRAM usage, and induce CPU based stutters

***

### **after_reset_maid** 

Controls how much full cleanups will be performed after device reset call

**Default**: 2

**Valid values**: 0-INF

**Comment**: 

If > 0, will trigger full GC clean N times after device reset is called

RAM usage will be lower on map changes/videomode changes/etc, but some lags can be ocurred after said actions

Lowering this value will increase RAM and VRAM usage, and lower CPU based stutters

Increasing this value will decrease RAM and VRAM usage, and induce CPU based stutters

# **[sdb]**

Shader database configuration

### **keep_pairs** 

Keep or delete unused shader pairs

**Default**: 1

**Valid values**: 0-1

**Comment**: 

If 1 - keeps shader pairs after original shader deletion.

If 0 - Immediately deletes them.

Keeping shader pairs helps the rare occurance of (gw2::device_uncache) which causes lag, but increases RAM/VRAM usage on long game sessions.
Also needed for the PSO precompile feature.

***

### **load_pso_cache**

Controls PSO cache loading

**Default**: 0

**Valid values**: 0-1

**Comment**: 

When enabled, this fixes missing graphics/delayed graphics/pop-ins/wrong looking texturing/long graphics load time, 

if enough data is present in PSO cache

Will not work without keep_pairs=1 and vfs precache mask enabled for PSO related bids

```
0 - do not load pso cache at startup
1 - load PSO cache & precompile PSOs at startup
```

This will increase memory usage from startup. 

***

### **save_pso_cache**

Controls PSO cache saving

**Default**: 0

**Valid values**: 0-1

**Comment**: 

```
0 - disable
1 - save PSO cache & precompile list data
```

This will lower performance if enabled

Continuously running the game with this value set to 1 will keep increasing amount of PSO to precompile (i.e. the game will keep increasing amounts of used RAM/VRAM that is used if pso cache loading is enabled).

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

Set 1 to write shader profiles. Shader profiles define HLSL recompilation result.

Consider setting this option to 1 only if YOU KNOW WHAT YOU DOING OR FOLLOWING SOME INSTRUCTIONS!

Read more here: https://github.com/megai2/d912pxy/wiki/HLSL-recompilation-and-loading#shader-profiles

***

### **force_unused_regs** 

Forces HLSL recompiler to define unused registers

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Obsolete, not use

***

### **allow_realtime_checks** 

Defines how to handle DX9 shader binding realtime checks

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 1 will enable realtime checks making every PSO-VS-PS triplet checked for compatibility in realtime.

This "checking" will generate a big amount of derived HLSL code. 

On one side it fixes some wrongly/non-clear defined shader IO signatures, on other side d912pxy will use more VRAM,RAM, disk space and more CPU time will be spend on recompilation (more load-ins).

Set this to 1 if there's permanently missing geometry (funny, but you actually don't see geometry).
Clear the shader cache completely before setting this option to 1.

***

### **nan_guard_flag** 

Defines how to handle DX9 NaN behaivour

**Default**: 81

**Valid values**: 0-255

**Comment**: 

This is a bit field defining a number of flags for HLSL recompiler.

```
Bit 0 - if set will prevent RCP opcode returning INF in VS
Bit 1 - if set will prevent RSQ opcode returning INF in VS
Bit 2 - if set will cull vertexes with NaN position
Bit 3 - if set will prevent NRM opcode returning NaN in VS
Bit 4 - if set will prevent RCP opcode returning INF in PS
Bit 5 - if set will prevent RSQ opcode returning INF in PS
Bit 6 - if set will ignore pixels with NaN color
Bit 7 - if set will prevent NRM opcode returning NaN in PS
```

This will only take effect after shader cache cleanup.

***

### **srgb_alphatest_flag** 

Defines how to handle DX9 alphatest and sRGB write/read states

**Default**: 0

**Valid values**: 0-15

**Comment**: 

This is a bit field defining a number of flags for HLSL recompiler.

```
Bit 0 - if set will force add sRGB write check on all PS
Bit 1 - if set will force add sRGB read check on all texture lookups
Bit 2 - if set will force add alphatest check on all PS
Bit 3 - if set will allow to read sRGB write state on sRGB write pass
```

This will only take effect after shader cache cleanup.

***

# **[replay]**

Replay feature configuration

### **replay**

Replay mt behaivour config

**Default**: 1

**Valid values**: 0-1

**Comment**: 

1 - use mulithreaded replay

0 - use passthru replay (currently not working, can be enabled only in compile time)

Setting 0 will reduce RAM and CPU usage but increase overall API overhead on render thread.

***

### **replay_threads**

Amount of replay threads

**Default**: 1

**Valid values**: 1-4

**Comment**: 

Amount of threads used to perform replay operations, 4 is max.
Mostly helps to increase max FPS on small draw call amounts per frame.(Low graphics effects settings)
Also helps to parallelize load on low single core CPUs.

Values greater then 1 currently requires powerfull GPU! If you hitting 100% GPU with 30 FPS when looking at sky, set it back to 1!

***

### **items_per_batch**

Amount of replay items per draw call

**Default**: 100

**Valid values**: from ~10 to how much your RAM can handle

**Comment**: 

Amount of replay commands allocated per 1 draw call.

If set lower than the average replay commands needed for game, expect crashes.

If set higher expect more base usage of RAM.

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

As write to crash.txt is unbuffered setting this to 0 will help with preformance if there are many messages in crash.txt.

Do not report crashes with this option set to 0!

***

### **load_rdoc**

Allows d912pxy to load RenderDoc

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting to 1 will make d912pxy try to load renderdoc.dll on startup.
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

When >0 it will keep textures on the upload queue if frame is rendered before that queue is empty.

Range of 5-10 is recommended.

Setting this to a value that's too high can create memory trashing if CPU can't keep with upload requests from game.

***

# **[batching]** 

Specifies options for GPU data batching algorithm

### **force_new**

Controls batch data set reusage

**Default**: 0

**Valid values**: 0-1

**Comment**:

Set 1 to force make new batch on every draw call
Set 0 to reuse batch if no data is written to GPU between draw calls

Keeping 0 will increase performance, while probably causing some rare GPU crashes(in BnS), set 1 if you experience them.

***

### **raw_gpuw**

Controls how GPU data writes are processed

**Default**: 0

**Valid values**: 0-1

**Comment**:

Setting 0 will use delta compression on CPU and unpack on GPU
Setting 1 will use will use simply memory copy on CPU and read on GPU

Use 1 if you are GPU bottlenecked. 

***

# **[misc]**

Various settings without categories

### **gpu_timeout**

GPU execute timeout time in ms

**Default**: 5000

**Valid values**: 0-INF

**Comment**: 

Windows DXGI can lock up the system's videofeed (it is 2019, welcome to the club!), so d912pxy tracks and resets locked thread.

This lockup can occur if something like RenderDoc is capturing a frame.

Or this can false trigger if your GPU can't handle the frame (By default this occurs if you have 0.2 FPS or lower)

Setting this too low will increace the possibility of false triggered thread reset, setting this too high will increase the delay on fullscreen focus switch while preventing false triggers.

***

### **dx_debug**

Enable DX12 debug runtime

**Default**: 0

**Valid values**: 0-1

**Comment**: 

If 1 it will load the debug runtime of DX12 and DXGI allowing you to record/debug various error/info messages

Do not set to 1 for normal usage as it will greatly increase CPU, RAM, VRAM, GPU usage and API overhead!

***

### **use_dx9**

Use internal DX9 proxy to record DX9 performance graph

**Default**: 0

**Valid values**: 0-1

**Comment**: 

If set to 1 will run in dx9 mode and record an "FPS vs Draw Calls" graph to d912pxy/dx9_perf_graph.html

***

### **draw_up_buffer_length**

Defines length of draw up call underlying buffer length

**Default**: FFFF

**Valid values**: FFFF to 256 MB

Set this higher if the draw up buffer is overflowed.

***

### **nv_disable_throttle**

Allows to disable nvidia power throttle

**Default**: 0

**Valid values**: 0-1

Set 1 to disable nvidia gpu dynamic power managment

**WARNING** this option is unsafe as it will left gpu in highpower state for

underfined time period if game crashes

Set 0(default) to keep things intact

***

# **[compat]**

Various compatibility settings

### **occlusion**

Defines how the occlusion query is executed.

**Default**: 1

**Valid values**: 0-3

**Comment**: 

If 0 it will not execute query and just returns 0 on all query results.

If 1 it will not execute query and just returns 1 on all query results.

If 2 or 3 will execute query. 

Query execution will create big amount of pipeline stalls, i.e. max FPS will greatly decrease!

***

### **clear**

Defines how render target and depth/stencil surfaces is cleared

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting to 0 will perform passthrough call to dx12 - low CPU overhead, probably GPU stalls

Setting to 1 will perform draw call based emulated surface clear - more CPU overhead, less GPU stalls

Try set this to 1 if you see unnatural GPU load.

***

### **cpu_api_reduction**

Manages extra CPU based graphics API calls reduction

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting to 0 will make some calls be passed to dx12 directly without extra checks

Setting to 1 will add CPU based checks prior to passing calls to dx12

0 - lower CPU overhead, higher GPU overhead

1 - higher CPU overhead, lower GPU overhead

This option only has any impact if the application API stream is bloated with reduntant calls

***

### **batch_commit**

Defines what type of draw call submissions will be used

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 0 will use the default passthrough like submissions

Setting 1 will use more CPU hungry state-checking submissions

Use 1 if you see instancing overdraw / wrong geometry

***

### **omrt_viewport_reset**

Enables additional viewport reset on render target switch

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting to 0 will not perform viewport reset on render target switch

Setting to 1 will perform that reset

Viewport reset on render target switch is default DX9 behaivour, but some applications always set viewport on render target switch by their own code.

***

### **unsafe_dup**

Controls Draw*PrimitiveUP safety checks

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Setting 1 will cut out vstream binds push/pop.
Settting 0 will keep it.

If game API stream ensures IB/VS/Freq reset after DUP calls, this can be set 1 to cut some overhead.
Otherwise keeping 0 is recommended.

***

# ***[vfs]***

### **root**

Defines vfs root path

**Default**: ./d912pxy/pck

**Valid values**: any valid path

**Comment**: 

Change it if you want to keep "*.pck" files somewhere else or to load them from other path.

***

### **memcache_mask**

**Default**: 63

**Valid values**: any hex value

**Comment**: 

Mask to define which "*.pck" files should be memcached on startup

Bits to "*.pck" list:

0x1 - shader_cso

0x2 - shader_profiles

0x4 - pso_cache

0x8 - pso_precompile

0x10 - shader_sources

0x20 - derived_cso_vs

0x40 - derived_cso_ps

***

### **write_mask**

**Default**: 0

**Valid values**: any hex value

**Comment**: 

Mask to define which VFS group will be in ready only mode

0x1 - shader_cso

0x2 - shader_profiles

0x4 - pso_cache

0x8 - pso_precompile

0x10 - shader_sources

0x20 - derived_cso_vs

0x40 - derived_cso_ps

***

# ***[extras]***

### **enable**

Enables/Disables extra features

**Default**: 0

**Valid values**: 0-1

**Comment**: 

If set 0, none of extra features will work.
If set 1, features enabled in this config section will be used.

Expect some performance drop when using all extra features.

***

### **fps_limit**

Controls FPS limiter

**Default**: 0

**Valid values**: 0-1000

**Comment**: 

If set to value other then 0, will limit max FPS to that value

***

### **show_fps**

Shows fps counter in overlay

**Default**: 0

**Valid values**: 0-1

***

### **show_draw_count**

Shows draw count in overlay

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Shows draw count and batch count. Batch count can be lower if some of batch data is reused.

Actual FPS depends on batch count more, that on draw count.

***

### **show_fps_graph**

Shows FPS graph

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Shows simple FPS-vs-time graph with 256 points 

***

### **show_timings**

Shows internal timings

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Currently will show time spent in Present call.
This time is sum of thread sync time and gpu wait time.

***

### **show_pso_compile_que**

Shows PSO compile queue length

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Shows how much PSO items are queued for compilation on PSO compile thread.

If this value is not 0, some draws are skipped while shaders are recompiled and loaded in.

If this value stuck on high numbers, even after game reload, consider using PSO precompile.

***

### **show_gc_que**

Shows cleanup thread queue length

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Shows how much objects are on cleanup thread queue.

This value and its behaivour can vary on pooling and cleanup configuration.

If you experience too much RAM/VRAM usage and this value is high, consider chainging pooling and cleanup configuration to use less RAM/VRAM

***

### **enable_config_editor**

Enables the in-game d912pxy config editor

**Default**: 0

**Valid values**: 0-1

**Comment**: 

Adds the function to edit d912pxy's configuration to the overlay. 

If any of the other "show_*" extras is enabled, a button to access the config editor will appear when the overlay is in edit mode. Otherwise, it will be the initial overlay window.

Restart the game to apply config changes.

***


# ***[end]***

This marks end of config file, DO NOT TOUCH THIS SECTION.








