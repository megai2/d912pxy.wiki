This build is compiled with ENABLE_METRICS and PERFORMANCE_GRAPH_WRITE defines for preprocessor.

# ENABLE_METRICS

Allows library to track and collect next data:

1. frame statistics
2. API overhead time
3. Some derived values

All data is written in realtime to local log file in P7Logs folder by P7 library.

While being optimized, this adds some extra overhead, keep this in mind!

## Using *.p7d files

To open this files you need to install a baical server application from 

[here](http://baical.net/downloads.html)([direct link](http://baical.net/files/BaicalServer.x64.v5.0.1.0.msi))

Open and import your p7d file.

You should see at least 4 items inside of newly imported Gw2-64.exe line.

1. "d3d9dev proxy < ... >" is a proxy library text log trace
2. "d912pxy" is a main library text log trace
3. "dheap" is a descriptor heap metrics data
4. "iframe" is a internal frame metrics data

### dheap metrics

Group: Slots

Number of free descriptor heap slots.

1. srv - shader resource view heap slots, that used to store textures/buffers descriptors
2. spl - sampler heap slots, used to store sampler configurations
3. rtv - render target view help slots, used to store render targets/surfaces
4. dsv - same as rtv but for depth buffers

### iframe metrics

Group: time

Basic frame time data

1. sync - time of frame that was spend in synchronisation between threads
2. prep - time of frame that was spend between iframe->start and iframe->end calls
3. exec - time of frame that was spend waiting for GPU work to be finished

Group: overhead

API overhead time

1. vstream - time spend on vertex stream related calls
2. texture - time spend on texture related calls
3. device - time spend on IDirect3DDevice9 calls
3. total - sum of 1,2 and 3

Group: derived

values derived from other counters

1. prep per batch - time spend in Start-End period for one batch
2. overhead per batch - time spend in API functions for one batch
3. app prep - % of "prep" time that was spend in app code, multiplied by 100

Group: counters

Various counters

1. draws - how many DrawIndexedPrimitive calls was made in one frame
2. cleans - how many objects was queued for deletion on this frame

# PERFORMANCE_GRAPH_WRITE 

Allows library to accumulate frame time statistic with dependance on draw call count.

_Saving of this data performed only on clean exit of application._

Data are saved in 1024x1024 png image named performance_graph.png in working directory, with next legend:

```
  X: 8 batch calls/point starting at 0 batches on left
  Y: 100us frame time / point starting at 10ms frame time on top
```

The more bright pixel is, the more frames in entire run was ended with particular frame time.