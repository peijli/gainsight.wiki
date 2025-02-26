# GPU Simulator Backend

The backend located under the `accel-sim` directory uses the Accel-Sim simulator to profile data lifetimes in applications. The simulator provides fine-grained memory access information by tracing SASS instructions on a simulated NVIDIA Ada Lovelace GPU.

## Usage

```bash
python3 accel_sim.py <program> <args>
python3 accel_sim.py [--sample] [--arch <arch>] [--delete] [--verbose] [--histogram] <program> <args>
```

### Arguments

| Argument      | Description                                            |
| ------------- | ------------------------------------------------------ |
| `program`     | The program to profile                                 |
| `args`        | Arguments to pass to the program                       |
| `--sample`    | Run the program with kernel sampling using PKS         |
| `--arch`      | The architecture to simulate (default: "SM89_RTX4090") |
| `--delete`    | Delete the traces directory before running             |
| `--verbose`   | Store verbose output from Accel-Sim                    |
| `--histogram` | Plot histograms of the simulation results              |

The `--sample` flag turns on [principal kernel selection](https://doi.org/10.1145/3466752.3480100) to select a subset of CUDA kernels to simulate, reducing simulation time.

The `--arch` flag specifies the architecture to simulate. The default architecture is `SM89-RTX4090`.
Available architectures include `SM3_KEPLER_TITAN`, `SM6_TITANX`, `SM7_GV100`, `SM7_QV100`, `SM7_TITANV`, `SM75_RTX2060`, `SM75_RTX2060_S`, `SM86_RTX3070`, and `SM89_RTX4090`.

## Output Files

The log files are saved under `$PROJECT_ROOT/logs/<program_name>` and include:

- `traces/`: Directory containing the generated SASS traces
- `traces/kernelslist.g`: File containing the list of kernels in the traces
- `<program_name>_<timestamp>.sim_cache.log`: Cache log file with detailed memory access information
- `<program_name>_<timestamp>.sim.log`: Main log file containing simulator output
- `<program_name>_<timestamp>.sim.csv`: CSV file with kernel-level simulation statistics
- `<program_name>_<timestamp>.sim_l1.csv`: L1 cache lifetime statistics in tabular format
- `<program_name>_<timestamp>.sim_l2.csv`: L2 cache lifetime statistics in tabular format
- `<program_name>_<timestamp>.sim_l1.png`: L1 cache lifetime histogram
- `<program_name>_<timestamp>.sim_l2.png`: L2 cache lifetime histogram

## Implementation Details

The profiler works through these main steps:

1. **Trace Generation**: Runs the program with the NVBit tracer to capture detailed SASS traces
2. **Optional Sampling**: If enabled, applies Principal Kernel Selection to reduce trace size
3. **Simulation**: Executes Accel-Sim on the generated traces with the specified architecture
4. **Post-processing**: Analyzes the simulation output to extract memory access patterns
5. **Visualization**: Generates histograms showing cache line lifetimes (optional)

## Key Components

- `AccelSimRunner`: Main class handling the execution flow
- `run_tracer()`: Generates SASS traces using NVBit
- `run_accel_sim()`: Executes the simulator on generated traces
- `run_sampling()`: Performs PKS to reduce trace size when sampling is enabled
- `run_post_processing()`: Processes simulator output to extract statistics

## Further Information

More information on Accel-Sim is available in the included README files as subpages to this wiki page.
They are adapted from the [Accel-Sim Framework repository](https://github.com/accel-sim/accel-sim-framework) and the [GPGPU-Sim Distribution repository](https://github.com/gpgpu-sim/gpgpu-sim_distribution)
