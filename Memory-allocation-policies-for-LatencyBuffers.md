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

### Configuration logic
The full configuration logic can be seen on the [IterableQueueModel](https://github.com/DUNE-DAQ/readoutlibs/blob/4aeac0eb6fd618d4df8fa84b5e597bf0603d6b84/include/readoutlibs/models/detail/IterableQueueModel.hxx#L39) `allocate_memory` function.

The valid configurations are presented as follows:
```
  assert(size >= 2);
  // TODO: check for valid alignment sizes! | July-21-2021 | Roland Sipos | rsipos@cern.ch

  if (intrinsic_allocator && alignment_size > 0) { // _mm allocator
    records_ = static_cast<T*>(_mm_malloc(sizeof(T) * size, alignment_size));

  } else if (!intrinsic_allocator && alignment_size > 0) { // std aligned allocator
    records_ = static_cast<T*>(std::aligned_alloc(alignment_size, sizeof(T) * size));

  } else if (numa_aware && numa_node >= 0 && numa_node < 8) { // numa allocator from libnuma
#ifdef WITH_LIBNUMA_SUPPORT
    records_ = static_cast<T*>(numa_alloc_onnode(sizeof(T) * size, numa_node));
#else
    throw GenericConfigurationError(ERS_HERE,
                                    "NUMA allocation was requested but program was built without USE_LIBNUMA");
#endif
  } else if (!numa_aware && !intrinsic_allocator && alignment_size == 0) {
    // Standard allocator
    records_ = static_cast<T*>(std::malloc(sizeof(T) * size));

  } else {
    // Let it fail, as expected combination might be invalid
    // records_ = static_cast<T*>(std::malloc(sizeof(T) * size_);
  }
```
