Unpack d912pxy folder next to 64-bit Client.exe

Install via installer to root folder or copy d912pxy/dll/release/d3d9.dll next to Client.exe

Run game once to generate default d912pxy/config.ini

Set config values

```
allow_realtime_checks=1
occlusion=1
clear=0
cpu_api_reduction=1
batch_commit=1
omrt_viewport_reset=1
draw_up_buffer_length=FFFFF
enable_profiling=1
```

Delete all pck files in d912pxy/pck/

Run game for a period of time to generate shader profiles or skip this step and take pck files from https://github.com/megai2/d912pxy/tree/bns-draft/bin/d912pxy/pck

Note on profiling: You don't need to wait for whole scene/effects to load, just visit locations / spam skills once.

Set config value enable_profiling=0

Delete all but shader_profiles.pck pck files in d912pxy/pck/ 

Run game and look how it works. 

If there is no crashes set enable_veh=0 in config file (this is **very important** for performance!)

Run game and hope it works fine!

One quick note: GPU usage will be much *bigger* if you have shadow range gfx setting more than 1