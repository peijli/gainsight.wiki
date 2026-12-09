# NCU Execution Profiler

> [!warning]
> The `backend/ncu-nvbit` tool that this profiler depends on was removed before the repository was archived. This page is kept for reference only.

A tool for execution-based, kernel-level, runtime cache analysis using Nsight Compute and NVBit.

## Description

This script profiles a specified CUDA program using NVIDIA Nsight Compute CLI or NVBit. It allows the user to run Nsight Compute or NVBit on a given program with specified arguments and generates log files containing the profiling results.

## Usage

```bash
python3 ncu_exec.py [--dry-run] [--mangled] [--histogram] <program> <args>
```

## Pre-requisites

- The program must exist and be executable.
- The PROJECT_ROOT and CUDA_INSTALL_PATH environment variables must be set to the project root directory and the CUDA installation path, respectively.
- The Nsight Compute CLI must be installed and available.
- The NVBit library must be compiled and available in the $PROJECT_ROOT/backend/ncu-nvbit directory.

## Arguments

- `program`: The program to profile.
- `args`: Arguments to pass to the program.
- `--dry-run`: Print the command without running it (default: False)
- `--mangled`: Use mangled kernel names (default: False)
- `--histogram`: Generate histograms of the metrics (default: False)

## Output

The log files are saved under $PROJECT_ROOT/logs/<program_name> and contains the following files:
- `<program_name>_<timestamp>.ncu-rep`: Nsight Compute report
- `<program_name>_<timestamp>.nvbit`: NVBit log file
- `<program_name>_<timestamp>.exec_ncu.log`: Nsight Compute CLI command output
- `<program_name>_<timestamp>.kernels`: correspondence table between mangaled and unmangled kernel names
- `<program_name>_<timestamp>.exec.csv`: computed metrics for each kernel
- `<program_name>_<timestamp>.exec_l1.png`: L1 cache metrics plots
- `<program_name>_<timestamp>.exec_l2.png`: L2 cache metrics plots

## Architecture Configuration

The following GPU architecture parameters can be configured through environment variables:
- `GPU_FREQ`: GPU frequency in MHz (default: 1095 MHz for Hopper GPU, 2235 MHz for Lovelace)
- `L1_CACHE_SIZE`: L1 cache size in bytes (default: 256KB for Hopper, 128KB for Lovelace)
- `L2_CACHE_SIZE`: L2 cache size in bytes (default: 50MB for Hopper, 72MB for Lovelace)
- `SECTOR_SIZE`: Sector size in bytes (default: 32)

## Computed Metrics

For each kernel, the tool computes:
- Kernel execution time
- L1 cache metrics:
  - Active time
  - Read/write frequencies
  - Lifetime
  - Refreshes needed (based on 77μs retention time)
  - Cache utilization
- L2 cache metrics:
  - Active time
  - Read/write frequencies
  - Lifetime
  - Refreshes needed (based on 77μs retention time)
  - Cache utilization

## Implementation Details

The profiler works by:
1. Running Nsight Compute to collect kernel execution metrics
2. Running NVBit to track unique cache sectors accessed
3. Computing derived metrics by combining both datasets
4. Generating visualization and CSV output for analysis

## Addendum: Running NVBit without the Python script

If you want to use NVBit without the Python script, you can set the `CUDA_INJECTION64_PATH` environment variable to the path of the NVBit shared object file and run the application as you normally would.
Note that the alternative of setting the `LD_PRELOAD` environment variable would not work if the application is a Python executable.

```bash
# Assuming working directory is the root of the repository
CUDA_INJECTION64_PATH=./backend/ncu-nvbit/ncu-nvbit.so [application]
```
