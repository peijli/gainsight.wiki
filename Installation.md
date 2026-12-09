Setting up everything needed for GainSight to work can be a long and tedious process, thus please read the instructions carefully and follow them step by step.
We recommend using Docker to set up this project, but you may find it easier to set up the project manually if you are planning to contribute to the project.

There are also additional workloads not included in the GainSight submodule hierarchy or the Docker image that you can download and run.

# Prerequisites

- \*nix-based operating system with the x86_64 processor architecture. The following instructions are tailored for Ubuntu 22.04 with the apt package manager and the bash shell.
- At least 33 GB of free disk space and at least 16 GB of DRAM.
- NVIDIA GPU with architecture generations ranging from Kepler to Hopper.
- Git (the repository and all of its submodules are public on GitHub, so no SSH key or account is needed), plus `wget` or `curl` and `bzip2` to download the NVBit core

If you plan to use Docker, this project was originally built with Docker version 27.3.1 and NVIDIA Container Toolkit version 1.17.4.
Please refer to the [official Docker documentation](https://docs.docker.com/engine/install/) for instructions on how to install Docker and the [official NVIDIA Container Toolkit documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) for instructions on how to install the NVIDIA Container Toolkit.

If you are planning to build and run the tool from source, you will need to install CUDA Toolkit version 11.8 and NVIDIA Nsight Compute v2025.1.0.
Please refer to the [NVIDIA CUDA Toolkit documentation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) for instructions on how to install the CUDA Toolkit and the [NVIDIA Nsight Compute documentation](https://developer.nvidia.com/tools-overview/nsight-compute/get-started) for instructions on how to install Nsight Compute.

# Docker Installation

Docker is the preferred method of running this project.

> [!note]
> Prebuilt images are no longer available: the images previously published to the Stanford Container Registry were retired. Build the image locally as described below.

## 1. Building the Docker Image

This project was originally built with Docker version 27.3.1 and NVIDIA Container Toolkit version 1.17.4.
It is assumed that you are running a *nix-based operation system of the x86_64 architecture with an NVIDIA GPU from anywhere between the Kepler and Hopper architectures.
Please refer to the [official Docker documentation](https://docs.docker.com/engine/install/) for instructions on how to install Docker and the [official NVIDIA Container Toolkit documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) for instructions on how to install the NVIDIA Container Toolkit.

Please first clone the repository and set the `PROJECT_ROOT` environment variable to point to the root of the cloned repository.
It is essential to clone this repository with the `--recursive` flag to ensure that all submodules are cloned as well. 

```bash
# Clone the repository with submodules
git clone --recursive https://github.com/peijli/gainsight.git
cd gainsight
```

After cloning, please set up the `PROJECT_ROOT` environment variable to point to the root of the cloned repository.
This is essential for the build process and for running the workloads since many other environment variables are set relative to this path.

```bash
# Set PROJECT_ROOT to the path of the cloned repository
export PROJECT_ROOT=$(pwd)
```

After installing Docker and the NVIDIA Container Toolkit, you can build the Docker image by running the following command from the root of the cloned repository.
The build downloads NVIDIA's NVBit core from the official NVBit 1.7.4 release automatically (see [Fetch the NVBit Core](#6-fetch-the-nvbit-core-and-set-up-symbolic-links)).

```bash
DOCKER_BUILDKIT=1 docker build --target final -t gainsight:latest .
```

The build process will take up to 1 hour and requires up to 64GB of disk space.

## 2. Running the Docker Image

Use the following command to run the Docker image.
Note that the `--gpus all` flag is required to enable GPU acceleration, and the `--rm` flag is optional but recommended to remove the container after it is stopped; the `-it` flag is required to interact with the container through the terminal.

```bash
docker run --gpus all -it --rm --cap-add=SYS_ADMIN gainsight:latest
cd /gainsight && conda activate gainsight
```

# Manual Installation

Please follow the instructions carefully if you prefer a manual installation over the Docker method or if you need to develop or modify the code.

## 1. Install System Dependencies

```bash
# Update package lists
sudo apt-get update && sudo apt-get -y upgrade

# Install essential packages
sudo apt-get -y install git openssh-client wget build-essential g++ vim \
    cmake xutils-dev bison zlib1g-dev flex libglu1-mesa-dev libssl-dev \
    libxml2-dev libboost-all-dev libxml2-dev freeglut3-dev libxmu-dev \
    libxi-dev bzip2
```

## 2. Install CUDA and cuDNN

If you haven't already installed CUDA 11.8 and cuDNN:

1. Download CUDA 11.8 from [NVIDIA's website](https://developer.nvidia.com/cuda-11-8-0-download-archive)
2. Follow the installation instructions provided by NVIDIA
3. Install NVIDIA Nsight Compute 2025.1.0 from [NVIDIA's website](https://developer.nvidia.com/nsight-compute)
   - Ensure you have the correct version for your system
   - Follow the installation instructions provided by NVIDIA
4. (Optional) Install cuDNN 9 for CUDA 11.8 following [NVIDIA's cuDNN installation guide](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)

## 3. Install uv (or Set Up a Conda Environment)

GainSight's Python environment is defined in `pyproject.toml` and `uv.lock` at the repository root and is managed with [uv](https://docs.astral.sh/uv/).
One environment covers GainSight and every Python-using submodule: Accel-Sim's utility scripts, GPGPU-Sim's AerialVision, and the GainSight fork of SCALE-Sim v2.
uv downloads Python 3.12 by itself, so no conda installation is needed.

```bash
# Install uv (see https://docs.astral.sh/uv/getting-started/installation/ for other methods)
curl -LsSf https://astral.sh/uv/install.sh | sh
```

The environment itself is created in [step 7](#7-install-python-dependencies), after the repository is cloned.

<details>
<summary>Alternative: conda environment (what the Docker image uses)</summary>

Follow the instructions on the [Anaconda website](https://docs.anaconda.com/anaconda/install/) to install Anaconda or Miniconda.

Then create a conda environment for Gainsight.
Note that the conda environment must be created with Python 3.12.

```bash
# Create a conda environment for Gainsight
conda create -y -n gainsight python=3.12
conda activate gainsight
```

It is assumed that the environment variable `CONDA_PREFIX` is set to the path of the conda environment.
Manually set it if necessary.

```bash
# Set CONDA_PREFIX to the path of the conda environment
export CONDA_PREFIX=$(conda info --base)/envs/gainsight
```

</details>

## 4. Clone the Repository

It is essential to clone this repository with the `--recursive` flag to ensure that all submodules are cloned as well. 

```bash
# Clone the repository with submodules
git clone --recursive https://github.com/peijli/gainsight.git
cd gainsight
```

After cloning, please set up the `PROJECT_ROOT` environment variable to point to the root of the cloned repository.
This is essential for the build process and for running the workloads since many other environment variables are set relative to this path.

```bash
# Set PROJECT_ROOT to the path of the cloned repository
export PROJECT_ROOT=$(pwd)
```

Also create a log directory to store the logs generated by the workloads.

```bash
mkdir -p logs
```

## 5. Set Up Environment Variables

### 5.1. Set Up Environment Variables for CUDA and Nsight Compute

First set `CUDA_INSTALL_PATH` and `PTXAS_CUDA_INSTALL_PATH` to the path where CUDA is installed.
Also append the Python API for Nsight Compute to `PYTHONPATH` by adding the Nsight Compute install path to it.
If you installed cuDNN in a previous step, set `CUDNN_PATH` to the path where cuDNN is installed.

```bash
export CUDA_INSTALL_PATH=/usr/local/cuda-11.8
export PTXAS_CUDA_INSTALL_PATH=/usr/local/cuda-11.8
export CUDNN_PATH=/usr/include  # Optional
```

Since the path to Nsight Compute is variable on the version of the application, you will need to set an additional environment variable to point to the Nsight Compute version you installed.

```bash
export NCU_VERSION=$(ncu --version | grep "Version" | sed -E 's/Version ([0-9]+\.[0-9]+\.[0-9]+).*/\1/')
```

### 5.2. Set up PATH and loader/linker variables

Add the CUDA binaries to the system PATH and set Python to use the Nsight Compute Python API.

```bash
export PATH=${CUDA_INSTALL_PATH}/bin:${PATH}
export PYTHONPATH=/opt/nvidia/nsight-compute/${NCU_VERSION}/extras/python:${PYTHONPATH}
```

Set the `LD_LIBRARY_PATH` and `LDFLAGS` environment variables to include the paths to the CUDA libraries and the conda environment libraries.

```bash
export LD_LIBRARY_PATH=$CUDA_INSTALL_PATH/lib64/stubs:$CUDA_INSTALL_PATH/lib64:$CUDA_INSTALL_PATH/lib:$CUDNN_PATH:/usr/lib/x86_64-linux-gnu:/usr/lib:$LD_LIBRARY_PATH
export LDFLAGS="-L/usr/local/cuda/lib64/stubs/ -L$CUDA_INSTALL_PATH/lib64 -L$CUDA_INSTALL_PATH/lib -L$CUDNN_PATH -L/usr/lib/x86_64-linux-gnu -L/usr/lib"
```

### 5.3. Set up additional environment variables

The following additional environment variables are required to point to various components of the GPU simulator backend.

```bash
export ACCELSIM_ROOT=$PROJECT_ROOT/backend/accel-sim/gpu-simulator
export GPGPUSIM_ROOT=$PROJECT_ROOT/backend/accel-sim/gpu-simulator/gpgpu-sim
export GPUAPPS_ROOT=$PROJECT_ROOT/workloads/accel-sim-benchmarks
```

## 6. Fetch the NVBit Core and Set Up Symbolic Links

The `lib/nvbit_release` submodule ([peijli/NVBit](https://github.com/peijli/NVBit), branch `gainsight`) contains the NVBit tools used by GainSight, but not NVIDIA's proprietary NVBit core (`core/libnvbit.a` and its headers).
Download the core from NVIDIA's official NVBit 1.7.4 release with the bundled script, which checks the archive's SHA-256 and extracts it into `lib/nvbit_release/core` (ignored by git).
Running it means you accept the NVIDIA EULA in `lib/nvbit_release/EULA.txt`.

```bash
bash $PROJECT_ROOT/lib/nvbit_release/fetch_nvbit_core.sh
```

Certain components of the project require symbolic links to be set up for proper functionality, including but not limited to the dynamically linked libraries and the NVBit runtime.

```bash
# Navigate to project root
cd $PROJECT_ROOT

# Create symbolic links for NVBit
rm -rf $PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit/nvbit_release
ln -sfn $PROJECT_ROOT/lib/nvbit_release $PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit/nvbit_release

# Create symbolic links for PyBind11
rm -rf $PROJECT_ROOT/backend/accel-sim/gpu-simulator/extern/pybind11
mkdir -p $PROJECT_ROOT/backend/accel-sim/gpu-simulator/extern
ln -sfn $PROJECT_ROOT/lib/pybind11 $PROJECT_ROOT/backend/accel-sim/gpu-simulator/extern/pybind11

# Create dynamic links for conda environment (only if you use conda; uv's .venv already has lib64)
ln -sfn $CONDA_PREFIX/lib $CONDA_PREFIX/lib64
# Create dynamic links for cuDNN if installed
ln -sfn $CUDNN_PATH/lib $CUDNN_PATH/lib64
```

## 7. Install Python Dependencies

With uv, run the following from the repository root (all submodules must be checked out, because SCALE-Sim v2 is installed from `backend/scalesim/scale-sim-v2` in editable mode):

```bash
cd $PROJECT_ROOT
uv sync
source .venv/bin/activate
```

`uv sync` creates `.venv` with Python 3.12 and the exact versions in `uv.lock`, including PyTorch built for CUDA 11.8 from the PyTorch wheel index.
It installs every dependency group by default:

| Group | Contents |
|---|---|
| (always) | Analysis stack (NumPy, pandas, SciPy, Matplotlib, seaborn, scikit-learn), Accel-Sim utility dependencies (PyYAML, psutil, Plotly, Kaleido), SCALE-Sim v2, and AerialVision dependencies (Pmw, PLY) |
| `workloads` | PyTorch, torchvision, torchaudio, Transformers, Accelerate, Optimum, Diffusers and the Hugging Face Hub client, for `workloads/mlperf-hugging-face` |
| `notebook` | JupyterLab, ipykernel, ipywidgets and librosa, for the notebooks under `notebook/` |
| `pytorch-examples` | Packages from `requirements.txt` used only by the optional [PyTorch Examples](#pytorch-examples) workloads |

Run `uv sync --no-default-groups` to install only the first row, or add `--group <name>` to select individual groups.
Instead of activating `.venv`, you can also prefix commands with `uv run`.
Once `setup.sh` exists (copied from `setup_template.sh`), it and the scripts under `scripts/` activate `.venv` automatically and fall back to conda when `.venv` does not exist.

The Nsight Compute Python API (`ncu_report`) is not on PyPI; it comes from `PYTHONPATH` as set in [step 5.2](#52-set-up-path-and-loaderlinker-variables).
`torchtext` and `torchdata` are not included: nothing in the repository imports them, and their final releases are incompatible with the PyTorch version that current Transformers requires.

<details>
<summary>Alternative: install into a conda environment with pip</summary>

```bash
# Activate conda environment if not already activated
conda activate gainsight

# Install PyTorch with CUDA 11.8 support
pip install torch torchdata torchtext torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Install other required packages
pip install -I -r requirements.txt

# Install the GainSight fork of SCALE-Sim v2
pip install -e backend/scalesim/scale-sim-v2
```

</details>

## 8. Build Required Components

Even though most of this project is written in Python, there are some components that require compilation, specifically the GPU simulator backend forked from the Accel-Sim project, as well as its various CUDA-based workloads.

### 8.1. Build Accel-Sim Tracer

```bash
cd $PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit
export BASH_ROOT=$PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit
make -j$(nproc)

# Set additional environment variables specific to the tracer
export TRACER_PATH=$PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit
export TRACER_TOOLS=$PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit/tracer_tool
export TRACER_LIB=$PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit/tracer_tool/tracer_tool.so
export TRACER_POST_PROCESS=$PROJECT_ROOT/backend/accel-sim/util/tracer_nvbit/tracer_tool/traces-processing/post-traces-processing
```

### 8.2. Build Accel-Sim

```bash
cd $PROJECT_ROOT/backend/accel-sim/gpu-simulator/
source setup_environment.sh
make -j$(nproc)
```

### 8.3. Build Polybench Benchmark Workloads

The Polybench workloads are located in the `workloads/polybenchGpu/CUDA` directory. Clone the repository from <https://github.com/peijli/polybenchGpu.git> if it is not already present.
Then compile the workloads using the provided script.

```bash
cd $PROJECT_ROOT/workloads/polybenchGpu/CUDA
bash compileCodes.sh
```

# Downloading and Running Additional Workloads

These additional workloads are not required for the main functionality of the project, are not included in the arXiv preprint artifacts, and are not fully tested to work.

## CUDA Samples

```bash
cd $PROJECT_ROOT/workloads
wget https://github.com/NVIDIA/cuda-samples/archive/refs/tags/v11.8.tar.gz
tar -xzvf v11.8.tar.gz && rm -rf v11.8.tar.gz
cd $PROJECT_ROOT/workloads/cuda-samples-11.8
make -j$(nproc)
```

## Pytorch Examples

`pytorch/examples` is a repository showcasing examples of using PyTorch. The goal is to have curated, short, few/no dependencies high quality examples that are substantially different from each other.
GainSight's lightly modified fork of this repository was hosted on `code.stanford.edu` and has not been migrated, so clone the upstream repository instead:

```bash
cd $PROJECT_ROOT/workloads
git clone https://github.com/pytorch/examples.git pytorch-examples
```

## Additional Accel-Sim Benchmarks

Clone and build the additional Accel-Sim benchmarks as follows.
GainSight's fork (Accel-Sim Benchmarks) was hosted on `code.stanford.edu` and has not been migrated, so these commands use the upstream [GPU App Collection](https://github.com/accel-sim/gpu-app-collection) under the same directory name:

```bash
cd $PROJECT_ROOT/workloads
git clone https://github.com/accel-sim/gpu-app-collection.git accel-sim-benchmarks
cd accel-sim-benchmarks
source ./src/setup_environment
make all -i -j -C ./src
```

Some of the workloads in this repository require additional data files to run.
To download the necessary data files, run the following command.
Note that you need to have an additional 20 GB of free disk space to download the data files.

```bash
make data -C ./src
rm -rf all.gpgpu-sim-app-data.tgz
```
