To begin, clone the `hi-fever` repository from GitHub:

```
git clone https://github.com/PaleovirologyLab/hi-fever.git
```

HI-FEVER also requires a conda installation which can be downloaded from [here](https://docs.conda.io/en/latest/miniconda.html#linux-installers).


### Pixi installation - LINUX/Windows/Mac (OSX-64)

Once you have cloned the repository, the simplest way to run `hi-fever` is to install dependencies and run the workflow using [pixi](https://pixi.sh/latest/). On LINUX and Mac this can be done in the terminal and on Windows it can be done through the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).

Unfortunately the pixi installation does not work for Mac(OSX-ARM64) yet so please use Docker (instructions in the next section).

If running on Mac (OSX-64), ensure wget is installed for HI-FEVER to run correctly. You can install it using `brew install wget`.

1. Install Pixi:
```
curl -fsSL https://pixi.sh/install.sh | sh
```

2. Install the dependencies for HI-FEVER:
```
pixi install
```

3. (Optional) Verify the installation by running a test. Download all files from the [sample run](https://osf.io/y357r/files/osfstorage) folder in our OSF repository into the hi-fever/data directory.  Run the following commands to unzip the diamond databases and test HI-FEVER:
```
tar -xf MINI-nr_rep_seq-clustered_70id_80c_wtaxa.dmnd.tar.xz
tar -xf MINI_rvdbv28_wtaxa.dmnd.tar.xz
pixi run test
```

4. Run the HI-FEVER workflow. This can be done either through apptainer (add `-profile apptainer`: recommended for Linux/WSL) or conda (add `-profile conda`: for Mac users).
```
pixi run nextflow main.nf [args]... -profile apptainer
```

#### Pixi notes
* Running pixi install, or any command that needs the pixi environment (such as pixi shell or pixi run) will install the environment to a hidden software environment folder in the repository (.pixi folder)
* This has a fixed version of Nextflow & Apptainer, which can be edited via the pixi.toml file, if new features are needed
* When pixi solves the environment it also creates a pixi.lock file, which pins down all the other dependencies to exact versions. If someone else builds the environment when a lock file is present, it doesn't need to solve the environment & will just use the solution the lock file. Thus pixi installation is a really good way for users to ensure the exact same runtime environment is present on their system. If you change the toml, the lock file will also be updated on the next environment solve, so it should always be git tracked alongside the latest pixi.toml.


### Docker installation for Mac (Arm64)

To run hi-fever on macOS (arm64 architecture), first download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1) Open Docker Desktop and start a terminal tab.

2) Check that the docker installation is working by typing `docker run hello-world`.

3) Pull the `hi-fever-arm64` docker image from [Docker Hub](https://hub.docker.com/r/jgninobarreat/hi-fever-arm64/tags) using the following command:

```
docker pull jgninobarreat/hi-fever-arm64:v2.0
```

4) Check that the image was downloaded successfully by typing `docker images`.

5) Locate the image ID (e.g. 97e981366f86) and start a new docker container:

```
docker run -it  <image ID>
```
6) Open a new terminal (outside the container) and type `docker ps` to list the container info, including the container ID (e.g. 87eec0e43dbb).

7) Inside the docker container, make a new directory called "analysis".

```
mkdir analysis
``` 

8) Use the docker copy command to place the hi-fever code and data in the container (from the terminal tab outside the container).

```
docker cp <path to file or directory> <container ID>:/analysis
```

9) Run the hi-fever pipeline normally as you would outside of docker:

```
nextflow main.nf ...
```

10) Once the analysis is completed, you can copy the results files out of the container with the docker copy command.

```
docker cp <container ID>:/analysis/<path to file or folder> .
```



## Alternative installation methods
Aside from the recommended installation methods above, there are alternative installation methods provided below:

### Conda installation (LINUX/Windows)
**Requirements:** If conda is not installed in your work station, install it from [here](https://docs.conda.io/en/latest/miniconda.html#linux-installers).
To run hi-fever using the conda package manager (without pixi), we have provided an environment.yml file in the `hi-fever/docker` directory. This will install the dependencies required by HI-FEVER.

1. Create the `hi-fever` environment:
```
conda env create -f environment.linux.yml
```
2. Activate the environment: 
```
conda activate hi-fever
```
3. Run the workflow:
```
nextflow main.nf [args]...
```

**Using a job-scheduler**

On HPC clusters a job scheduler such as SLURM is usually installed.
To run the `Pixi` environment on compute nodes, a template SLURM script is provided (`cluster-hi-fever.slurm`). To submit on a cluster:

```
sbatch cluster-hi-fever.slurm
```

### Docker image (LINUX)
When working on a cloud environment you might want to create a singularity image. If working on a MAC with the arm64 architecture (M1 chip, 2020 onwards) please follow the Mac-specific instructions in the previous section.

**Requirements:**
- Nextflow: can be installed via [this link](https://www.nextflow.io/docs/latest/getstarted.html). It should also be added to your `$PATH`.
- Docker Engine: can be installed, for ubuntu from [here](https://docs.docker.com/engine/install/ubuntu). Confirm that the the installation is working running `sudo docker run hello-world`.

1. Configure Docker to run as a non-root user:
```
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```

2. Build and check the hi-fever Docker image:
```
cd docker
docker build -t hi-fever .
docker images
cd ..
```

3. Run the workflow:
```
nextflow main.nf -with-docker hi-fever
```