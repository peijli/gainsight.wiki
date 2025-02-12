The `/backend` directory is a collection of backends that can be used to profile data lifetimes in applications. 
The backends are organized by the simulator or instrumentation tool they use, listed below:

- `ncu-nvbit`: NVIDIA Nsight Compute CLI with NVBit, providing kernel-level, coarse-grained memory access information by profiling execution on physical hardware.
- `accel-sim`: Accel-Sim, a cycle-accurate simulator for NVIDIA GPUs, providing fine-grained memory access information by tracing SASS instructions on a simulated GPU.

The NVBit tool is forked from [release version 1.7](https://github.com/NVlabs/NVBit/releases/tag/1.7) 
from NVIDIA Corporation. Additional changes to the forked code falls under the Apache 2.0 license.
The Accel-Sim tool is forked from [commit 73f9fac](https://github.com/accel-sim/accel-sim-framework/commit/73f9fac68a1a717750da54d2d867c7524b47b4c3) from the Accel-Sim Framework repository.
The GPGPU-Sim tool that Accel-Sim depends on is forked from [commit 667834](https://github.com/accel-sim/gpgpu-sim_distribution/commit/667834cfe5214523edd7769aeab77f91b7137686) from the GPGPU-Sim Distribution repository -- **note that later commits of the GPGPU-Sim repository introduced breaking changes to the Accel-Sim framework**.
