There are different memory allocation policies exist for the Folly queue based LatencyBuffer models:

```
"latencybufferconf": {
  "latency_buffer_alignment_size": 4096,
  "latency_buffer_intrinsic_allocator": false,
  "latency_buffer_numa_aware": false,
  "latency_buffer_numa_node": 0,
  "latency_buffer_preallocation": false,
  "latency_buffer_size": 499968,
  "source_id": 100
},
```
### Alignment size
LatencyBuffers are memory aligned. The default is 4kB. For the zero-copy recording feature, one must tune the LB capacity and stored type adapter sizes accordingly. Example:

Bytes stored in total:

```N(element size multiple) x 4096(alignment size)  = M(LB capacity) x 5664(WIB2 superchunk size)```

For ProtoWIB superchunk an example is:

```691362 x 4096 = 499968 x 5568 = 2831818752 Bytes```

### NUMA aware allocator
LBs can be allocated with `libnuma` support to use `numa_alloc_onnode(sizeof(T) * size, numa_node)`.
Toggle the config of the LB to be NUMA aware. `readoutlibs` must be built with the `READOUT_USE_LIBNUMA` CMake config toggled to on. `numactl-devel` must be installed on the host. In the configuration specify which NUMA node to allocate on with the `numa_node` config parameter.



