# Execution-based `ncu-nvbit` Backend

The `ncu-nvbit` backend uses the NVIDIA Nsight Compute CLI and NVBit to profile memory accesses in an application. 
Two steps are required to profile an application using this backend:

- Run the application with the NVIDIA Nsight Compute CLI and NVBit to gather memory access information.
- Use the Nsight Compute and NVBit reports to generate data lifetime information for each memory access in the application.

Note that the slow-down of the application runtime compared to running the application without instrumentation is around 40-50x.

## Running Nsight Compute CLI and NVBit

The `backends/ncu-nvbit/launch_ncu.py` script controls the execution for both the NVIDIA Nsight Compute CLI and the NVBit instrumentation tool to gather all the memory access information we need to infer kernel-level data lifetimes. Running the script with the `--ncu` and `--nvbit` flags will run the application with the NVIDIA Nsight Compute CLI and NVBit, respectively. You can also run the script with the `--dry-run` flag to run the application without any instrumentation.

```bash
# Assuming working directory is the root of the repository
python3 backend/python-scripts/launch_ncu.py --ncu --nvbit [application] [arguments]
```

The script will run the application with the NVIDIA Nsight Compute CLI and NVBit, and save the Nsight Compute report to the `logs` directory. The script will also save the NVBit report to the `logs` directory if the `--nvbit` flag is used.
The standard output of the Python script will contain the following information, assuming the root of the repository is at `/gainsight` and the application is `polybench-gemm`:

```bash
Check /gainsight/logs/polybench-gemm/polybench-gemm_2025-02-12_06-51-22.ncu-rep for the Nsight Compute report
Check /gainsight/logs/polybench-gemm/polybench-gemm_2025-02-12_06-51-22.nvbit for the NVBit output
```

### Running Nsight Compute CLI and NVBit with a Python Executable

If you are running a Python script (i.e., a `.py` file) there are two ways to run the script with the `ncu-nvbit` backend:

```bash
# Assuming working directory is the root of the repository
python3 backend/python-scripts/launch_ncu.py --ncu --nvbit python3 [script].py [arguments]
python3 backend/python-scripts/launch_ncu.py --ncu --nvbit [script].py [arguments]
```

Both commands will infer the correct Python interpreter to use with the `sys.executable` attribute in the script.

## Running Frontend Scripts

The script at `frontend/ncu_frontend.py` consumes the Nsight Compute and NVBit reports to generate data lifetime information for each memory access in the application.
Provide the path to the Nsight Compute report and the NVBit report as arguments to the script to generate the data lifetime information.

```bash
# Assuming working directory is the root of the repository
python3 frontend/ncu_frontend.py logs/[application]/[application]_[timestamp].ncu-rep
python3 frontend/ncu_frontend.py logs/[application]/[application]_[timestamp].nvbit
```

Either of the above commands should work as long as the `.ncu-rep` and `.nvbit` files are in the same directory and have the same timestamp in their filenames.

## Using NVBit

If you want to use NVBit without the Python script, you can set the `CUDA_INJECTION64_PATH` environment variable to the path of the NVBit shared object file and run the application as you normally would.
Note that the alternative of setting the `LD_PRELOAD` environment variable would not work if the application is a Python executable.

```bash
# Assuming working directory is the root of the repository
CUDA_INJECTION64_PATH=./backend/ncu-nvbit/ncu-nvbit.so [application]
```

## Runtime Slowdown for this Backend

```bash
(lt-prof) peli@tambe-server-1:~/mem_profiler/workloads/pytorch-examples/mnist$ time ~/mem_profiler/backend/ncu-cli/launch_ncu.sh $CONDA_PREFIX/bin/python3 main.py --dry-run --epochs=1
Running program: /tools/miniconda3/envs/lt-prof/bin/python3 with arguments: main.py --dry-run --epochs=1
Train Epoch: 1 [0/60000 (0%)]   Loss: 2.299824

Test set: Average loss: 2.3642, Accuracy: 1053/10000 (11%)

Check /home/peli/mem_profiler/logs/python3/python3_2024-12-23_06-35-35.csv for the Nsight Compute report

real    1m59.740s
user    0m26.829s
sys     1m6.090s
(lt-prof) peli@tambe-server-1:~/mem_profiler/workloads/pytorch-examples/mnist$ time python3 main.py --dry-run --epochs=1
Train Epoch: 1 [0/60000 (0%)]   Loss: 2.299824

Test set: Average loss: 2.3642, Accuracy: 1053/10000 (11%)

real    0m4.671s
user    0m10.162s
sys     0m1.676s
```