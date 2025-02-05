To experiment with and explore HI-FEVER options we provide instructions on running a test dataset below. All data used for this test are available on our Open Science Framework repository [here](https://osf.io/y357r/) in the test_run folder.

**Preparation**

Ensure the required files are in the hi-fever/data folder:
* `20_per_fam_no_retro.fasta` protein query file
* `vertebrate_genomes_n5.txt` list of five vertebrate genome ftps
* `taxdump.tar.gz` taxonomy map file
* `MINI-nr_rep_seq-clustered_70id_80c_wtaxa.dmnd.tar.xz`: the minimal database built from the NCBI non-redundant database
* `MINI_rvdbv28_wtaxa.dmnd.tar.xz`: the minimal database built from the RVDB database

Unzip the reciprocal databases and taxonomy file with the following tar commands:
```
tar -xf taxdump.tar.gz
tar -xf MINI-nr_rep_seq-clustered_70id_80c_wtaxa.dmnd.tar.xz
tar -xf MINI_rvdbv28_wtaxa.dmnd.tar.xz
```

If using conda, activate the environment. If using Docker on Mac (arm64), open a terminal tab within Docker desktop. If using Docker on LINUX add the -with_docker flag to the run command below.

Run the HI-FEVER workflow from the root hi-fever folder with the following command (replacing the email address):

`nextflow main.nf --query_file_aa data/20_per_fam_no_retro.fasta --ftp_file data/vertebrate_genomes_n5.txt --email john.smith@email.com`

This will generate a folder called `output` with two subfolders: `accessory_fastas` and `sql`. These outputs are detailed on our [Usage page](https://github.com/PaleovirologyLab/hi-fever/wiki/Usage). For a guide on how to interpret these results, see our [Interpreting results page](https://github.com/PaleovirologyLab/hi-fever/wiki/Interpreting-results)