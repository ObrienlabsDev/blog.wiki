# Performance
- performance testing via single/multithreaded, gpu code - https://github.com/ObrienlabsDev/blog/issues/91
- gpu performance - https://github.com/obrienlabs/benchmark/issues/13
- cpu performance - https://github.com/ObrienlabsDev/performance/tree/main/cpu https://github.com/ObrienlabsDev/cuda/blob/main/add_example/kernel_collatz.cu https://github.com/obrienlabs/benchmark/issues/12

# Experiments
## 20241212: Observation
- Curiously - running VMs are around 10-25% faster than running native (edit - may be differences on OpenJDK and commercial JDK 21)
- 13900KS is still faster than the M4 for single core
- M4 Max is more than double the throughput than the 32 thread 13900/13900
- M4 Max 40 core GPU is around half the speed of a comparable NVidia RTX-3500 Ada generation mobile card - both of which have 5120 cores
- https://github.com/obrienlabs/benchmark/issues/12