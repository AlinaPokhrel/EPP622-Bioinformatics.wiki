Create a new directory 'apokhrel' in '/lustre/isaac/proj/UTK0318/analysis'
```
mkdir apokhrel
cd apokhrel
```
Create a directory for Test 3
```
mkdir Test3_assembly
cd Test3_assembly
```
Create a symbolic link to the raw data for assembling
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```
Download `conda`
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
### Flye
Install `Flye` using `conda`
***

Flye is a de novo assembler for single-molecule sequencing reads, such as those produced by PacBio and Oxford Nanopore Technologies.

***
Create a screen and run `Flye` and save the results in 'Assembly_results'
```
screen -s assembly
flye --nano-raw microcitrus_australasica_nanopore.4.fastq --out-dir ./Assembly_results --genome-size 330m --threads 8
```
### BBmap
BBMap: Short read aligner for DNA and RNA-seq data
***
Install and run `BBmap`
```
conda init
conda create -n bbmap bioconda::bbmap
conda activate bbmap
stats.sh assembly.fasta > BBmap.stats
```
### Compleasm 
Compleasm is a tool that assesses the completeness of genome assemblies. It's a reimplementation of BUSCO, but is faster and more accurate
***
Install `compleasm`
```
conda create -n compleasm bioconda::compleasm
```
Run the sript for `compleasm`
```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mstaton1@utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download viridiplantae_odb10
compleasm \
                run \
                -a assembly.fasta \
                -o assembly.stats.compleasm \
                -t 10 \
                -l viridiplantae_odb10
```
### Compleasm Results
lineage: viridiplantae_odb10
S:11.29%, 48
D:0.24%, 1
F:1.18%, 5
I:0.00%, 0
M:87.29%, 371
N:425
