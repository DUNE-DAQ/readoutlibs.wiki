## LatencyBuffer configuration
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
For optimal performance, the LatencyBuffers should be memory aligned as default with 4kB. For the zero-copy recording feature, one must tune the LB capacity and stored type adapter sizes accordingly. Example:

Bytes stored in total:

```N(alignment size multiplier) x 4096(alignment size)  = M(LB capacity) x 5664(adapter type size)```

For WIB2 superchunk an example is:

```691362 x 4096 = 499968 x 5664 = 2831818752 Bytes```


An example script to calculate this for WIBEthernet:

```
n=1
while n<10000000000:
    if n%4096==0 and n%7200==0:
        print n,'is multiple of 4096 and 7200'
        capacity = n/7200
        print capacity,' - capacity'
        break
    n+=1
```

Output:

```
921600 is multiple of 4096 and 7200
128  - capacity
```

So the multiples, aka N x 128 of WIBEthernet frames will be a sufficient latency buffer capacity to be 4kB aligned.

### Unaligned allocator
If the `alignment_size` is zero, the LBs are allocated with `std::malloc`.

### C++11 aligned allocator
LBs can be allocated with `std::aligned_alloc` when the alignment size is specified to be non zero.

### NUMA aware allocator
LBs can be allocated with `libnuma` support to use `numa_alloc_onnode` for the underlying memory buffer.

Toggle the config of the LB to be NUMA aware. `readoutlibs` must be built with the `READOUT_USE_LIBNUMA` CMake config toggled to on. `numactl-devel` must be installed on the host. In the configuration specify which NUMA node to allocate on with the `numa_node` config parameter.

### Intrinsic allocator
LBs can be allocated with the [Intel](https://www.intel.com/content/www/us/en/develop/documentation/cpp-compiler-developer-guide-and-reference/top/compiler-reference/intrinsics/data-align-mem-alloc-intrins-and-inline-asmbly/allocating-and-freeing-aligned-memory-blocks.html) `_mm_malloc` aligned allocator.

Toggle the config `intrinsic_allocator` to use this allocation policy. Alignment size must be non zero.

### Preallocation
An LB preallocation can be triggered with the config option `preallocation`. In this case, via the construction of the latency buffer instance, the underlying buffer is pre-filled up, then cleared. This is done in order to force page-fault in the memory. 

### Configuration logic
The full configuration logic can be seen on the [IterableQueueModel](https://github.com/DUNE-DAQ/readoutlibs/blob/4aeac0eb6fd618d4df8fa84b5e597bf0603d6b84/include/readoutlibs/models/detail/IterableQueueModel.hxx#L39) `allocate_memory` function.

The valid configurations are presented as follows:

```
  if (intrinsic_allocator && alignment_size > 0) { // _mm allocator
```

```
  if (!intrinsic_allocator && alignment_size > 0) { // std aligned allocator
```

```
  if (numa_aware && numa_node >= 0 && numa_node < 8) { // numa allocator from libnuma
#ifdef WITH_LIBNUMA_SUPPORT
    records_ = static_cast<T*>(numa_alloc_onnode(sizeof(T) * size, numa_node));
#else
    // error is thrown:
    // "NUMA allocation was requested but program was built without USE_LIBNUMA");
#endif
```

```
  if (!numa_aware && !intrinsic_allocator && alignment_size == 0) { // unaligned allocation
```

```
  } else {
    // Let it fail, as expected combination might be invalid
    // records_ = static_cast<T*>(std::malloc(sizeof(T) * size_);
```
