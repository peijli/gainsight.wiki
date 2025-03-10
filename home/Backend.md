The `/backend` directory is a collection of backends that can be used to profile data lifetimes in applications. 
The backends are organized by the simulator or instrumentation tool they use, listed below:

- `ncu-nvbit`: NVIDIA Nsight Compute CLI with NVBit, providing kernel-level, coarse-grained memory access information by profiling execution on physical hardware.
- `accel-sim`: Accel-Sim, a cycle-accurate simulator for NVIDIA GPUs, providing fine-grained memory access information by tracing SASS instructions on a simulated GPU.

The NVBit tool is forked from [release version 1.7](https://github.com/NVlabs/NVBit/releases/tag/1.7) 
from NVIDIA Corporation. Additional changes to the forked code falls under the Apache 2.0 license.
The Accel-Sim tool is forked from [commit 73f9fac](https://github.com/accel-sim/accel-sim-framework/commit/73f9fac68a1a717750da54d2d867c7524b47b4c3) from the Accel-Sim Framework repository.
The GPGPU-Sim tool that Accel-Sim depends on is forked from [commit 667834](https://github.com/accel-sim/gpgpu-sim_distribution/commit/667834cfe5214523edd7769aeab77f91b7137686) from the GPGPU-Sim Distribution repository -- **note that later commits of the GPGPU-Sim repository introduced breaking changes to the Accel-Sim framework**.

## Narrative about Sampling

It has been observed that much of the work in AI workloads is relatively repetitive.
For all the kernels in a workload that each perform a single linear algebra or parallel computation operation,
the data access patterns are often similar across the kernels.
This means that the data access patterns of a workload can be approximated by sampling a small number of kernels from the workload.

In order to acquire a representative sample of the data access patterns of a workload, we can obtain some rough runtime statistics of each kernel, and then cluster the kernels based on these statistics that are correlated with the data access patterns.

Then we can use the centroid of each cluster as a representative sample of the data access patterns of the workload.