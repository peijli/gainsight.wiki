# Setting Up the Gainsight Repository

## Docker Installation

Docker is the preferred method of running this project.

### Tambe Lab Server

If you are working on either `tambe-server-1` or `tambe-server-2`, you can skip the Docker build process and create containers directly from the prebuilt, locally hosted Docker image.
Note that the `--gpus all` flag is required to enable GPU acceleration, and the `--rm` flag is optional but recommended to remove the container after it is stopped; the `--it` flag is required to interact with the container through the terminal.

```bash
docker run --gpus all -it --rm scr.svc.stanford.edu/tambe-lab/gainsight:latest
# The working directory is /gainsight and the gainsight conda environment is already activated
```

<!-- TODO: Setup CI/CD workflow to enable automatic build post commit hook -->

### Building the Docker Image

This project was originally built with Docker version 27.3.1 and NVIDIA Container Toolkit version 1.17.4.
It is assumed that you are running a *nix-based operation system of the x86_64 architecture with an NVIDIA GPU from anywhere between the Kepler and Hopper architectures.
Please refer to the [official Docker documentation](https://docs.docker.com/engine/install/) for instructions on how to install Docker and the [official NVIDIA Container Toolkit documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) for instructions on how to install the NVIDIA Container Toolkit.

After installing Docker and the NVIDIA Container Toolkit, you can build the Docker image by running the following command. 

```bash
DOCKER_BUILDKIT=1 docker build --target base -t scr.svc.stanford.edu/tambe-lab/gainsight --ssh default=[PATH TO SSH PRIVATE KEY] .
```

Note that you will need to replace `[PATH TO SSH PRIVATE KEY]` with the path to your SSH private key that can grant you access to this repository.
The build process will take about 10 minutes and requires about 33 GB of disk space.

### Pulling a Prebuilt Docker Image

> [!Warning]
> This method is not recommended for use as the prebuilt Docker image is NOT up-to-date. Maybe this will change in the future if I get some sort of CI/CD pipeline set up.

A prebuilt Docker image is available on Stanford GitLab at [`scr.svc.stanford.edu/tambe-lab/gainsight:latest`](https://code.stanford.edu/tambe-lab/gainsight/container_registry/481).
To pull the prebuilt Docker image, run the following command.
Note that you will need a [personal access token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) to log in to the Stanford GitLab container registry.

```bash
docker login scr.svc.stanford.edu
# Enter your SUNet ID and generated personal access token when prompted
docker pull scr.svc.stanford.edu/tambe-lab/gainsight:latest
docker run --gpus all -it --rm scr.svc.stanford.edu/tambe-lab/gainsight:latest
cd /gainsight && conda activate gainsight
```

### Extra Data and Workload Downloads

The Docker image does not contain all the data necessary to run the workloads under `workloads/accel-sim-benchmarks`. To download the necessary data, run the following command:

```bash
cd /gainsight/workloads/accel-sim-benchmarks
make data -C ./src
rm -rf all.gpgpu-sim-app-data.tgz
``` 

In the meantime, there are additional sample CUDA programs that can be downloaded to test the profiler. To download these programs, run the following command:

```bash
# Get CUDA samples manually to reduce size of Docker images
cd /gainsight/workloads
wget https://github.com/NVIDIA/cuda-samples/archive/refs/tags/v11.8.tar.gz
tar -xzvf v11.8.tar.gz && rm -rf v11.8.tar.gz
cd /gainsight/workloads/cuda-samples-11.8
make -j$(nproc)
```
 
## Cloning the Repository for Development

It is essential to clone this repository with the `--recursive` flag to ensure that all submodules are cloned as well. If you have already cloned the repository without the `--recursive` flag, you can run the following command to clone the submodules:

```bash
# If cloning for the first time
git clone --recursive git@code.stanford.edu:tambe-lab/gainsight.git
# If you have already cloned the repository
git submodule update --init --recursive
```

## Conda Installation

> [!Warning]
> This installation method is considered deprecated and is not recommended for use. It is not guarenteed to work on almost any system other than the one it was originally developed on.

This project uses conda to manage dependencies. To install the necessary dependencies, run the following commands:

```bash
conda env create -f environment.yml
conda activate mem_profiler
```

The environment will contain version 11.8 of the NVIDIA CUDA Toolkit.

After installing the environment, you can setup relevant environment variables by running the following command:

```bash
source setup.sh
```

After you are done using the environment, you can deactivate it by running the following command:

```bash
source deactivate.sh
```
