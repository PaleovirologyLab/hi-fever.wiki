## Installation

First, clone the `hi-fever` repository from GitHub:

```
gh repo clone Paleovirology/hi-fever
```

### Conda installation

Once you have cloned the repository, the simplest way to run `hi-fever` is to create a conda environment using the `environment.yml` file to install of the dependencies including Nextflow.

**Requirements:** If conda is not installed in your work station, install it from [here](https://docs.conda.io/en/latest/miniconda.html#linux-installers).

1. Create the `hi-fever` environment:
```
conda env create -f environment.yml
```

2. Activate the environment: 
```
conda activate hi-fever
```

3. Run the workflow:
```
nextflow main.nf
```

**Optional: Conda via job-scheduler**

On HPC clusters a job scheduler such as SLURM is usually installed.
To run the `Conda` environment on compute nodes, a template SLURM script is provided (`cluster-hi-fever.slurm`). To submit on a cluster:

```
sbatch cluster-hi-fever.slurm
```

### Docker image 
When working on MAC computers or a cloud environment you might want to create a singularity image. If working on a MAC with the arm64 architecture (M1 chip, 2020 onwards) please follow the instructions in [#19](/../../issues/19).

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
