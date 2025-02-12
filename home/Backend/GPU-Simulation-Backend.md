# GPU Simulator Backend

The backend located under the `accel-sim` directory uses the Accel-Sim simulator to profile data lifetimes in applications. The simulator provides fine-grained memory access information by tracing SASS instructions on a simulated NVIDIA Ada Lovelace GPU.

## Running the Accel-Sim Backend with Default Configurations

The `accel-sim` backend can be run with the following command:

```bash
# Assuming working directory is the root of the repository
python3 backend/python-scripts/accel-sim.py [--sample] [--arch ARCH] program [arguments]
```

The `--sample` flag turns on [principal kernel selection](https://doi.org/10.1145/3466752.3480100) to select a subset of CUDA kernels to simulate, reducing simulation time.

The `--arch` flag specifies the architecture to simulate. The default architecture is `SM89-RTX4090`.
Available architectures include `SM3_KEPLER_TITAN`, `SM6_TITANX`, `SM7_GV100`, `SM7_QV100`, `SM7_TITANV`, `SM75_RTX2060`, `SM75_RTX2060_S`, `SM86_RTX3070`, and `SM89_RTX4090`.

## Further Information

More information on Accel-Sim is available in the included README files as subpages to this wiki page.
They are adapted from the [Accel-Sim Framework repository](https://github.com/accel-sim/accel-sim-framework) and the [GPGPU-Sim Distribution repository](https://github.com/gpgpu-sim/gpgpu-sim_distribution)
