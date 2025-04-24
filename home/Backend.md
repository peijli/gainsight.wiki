The `/backend` directory is a collection of backends that can be used to profile data lifetimes in applications. 
The backends are organized by the simulator or instrumentation tool they use, listed below:

- `ncu-nvbit`: NVIDIA Nsight Compute CLI with NVBit, providing kernel-level, coarse-grained memory access information by profiling execution on physical hardware.
- `accel-sim`: Accel-Sim, a cycle-accurate simulator for NVIDIA GPUs, providing fine-grained memory access information by tracing SASS instructions on a simulated GPU.

The NVBit tool is forked from [release version 1.7](https://github.com/NVlabs/NVBit/releases/tag/1.7) 
from NVIDIA Corporation. Additional changes to the forked code falls under the Apache 2.0 license.
The Accel-Sim tool is forked from [version 1.3.0](https://github.com/accel-sim/accel-sim-framework/releases/tag/v1.3.0) of the Accel-Sim repository.
The SCALE-Sim tool is forked from version 2 of the SCALE-Sim repository.
The GPGPU-Sim tool that Accel-Sim depends on is forked from [version 4.2.1](https://github.com/gpgpu-sim/gpgpu-sim_distribution/releases/tag/v4.2.1) of the GPGPU-Sim repository.

## Narrative about Sampling

It has been observed that much of the work in AI workloads is relatively repetitive.
For all the kernels in a workload that each perform a single linear algebra or parallel computation operation,
the data access patterns are often similar across the kernels.
This means that the data access patterns of a workload can be approximated by sampling a small number of kernels from the workload.

In order to acquire a representative sample of the data access patterns of a workload, we can obtain some rough runtime statistics of each kernel, and then cluster the kernels based on these statistics that are correlated with the data access patterns.

Then we can use the centroid of each cluster as a representative sample of the data access patterns of the workload.