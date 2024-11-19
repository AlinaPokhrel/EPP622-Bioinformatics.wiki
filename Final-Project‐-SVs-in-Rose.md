### Worked in ISAAC
Install all dependencies needed in the process of Structural variants analysis
```
conda install -c bioconda fastqc
conda install -c bioconda trimmomatic
conda install -c bioconda minimap2
conda install -c bioconda CuteSV
```
Directory to work in ISAAC
```
cd /lustre/isaac/proj/UTK0318/analysis/apokhrel
```
New directory for final project
```
mkdir FinalProject
cd FinalProject
```
Download reference genome of Rosa chinensis from NCBI
```
wget https://api.ncbi.nlm.nih.gov/datasets/v2/genome/accession/GCA_041222415.1/download?include_annotation_type=GENOME_FASTA&include_annotation_type=GENOME_GFF&include_annotation_type=RNA_FASTA
```
Download `SRAtoolkit` for downloading SRAs of Rosa species
```
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz
```
Extract the toolkit
```
tar -xvzf sratoolkit.3.1.1-ubuntu64.tar.gz
```
Add the toolkit to your current path
```
export PATH=$PATH:$(pwd)/sratoolkit.current-ubuntu64/bin
```
Download SRAs using `prefetch` and convert to fastq format using `fasterq-dump`
```
prefetch SRR6902063 & fasterq-dump SRR6902063 #Rosa chinensis
prefetch ERR11512316 & fasterq-dump ERR11512316 #Rosa rugosa
prefetch ERR13660022 & fasterq-dump ERR13660022 #Rosa canina
prefetch SRR13856758 & fasterq-dump SRR13856758 #Rosa moschata
```
