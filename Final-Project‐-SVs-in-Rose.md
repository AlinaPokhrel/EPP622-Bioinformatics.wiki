### Worked in ISAAC
### Install all necessary packages needed in the process of Structural variants analysis
```
conda install -c bioconda fastqc
conda install -c bioconda fastplong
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
### Download reference genome of Rosa chinensis from NCBI
```
wget https://api.ncbi.nlm.nih.gov/datasets/v2/genome/accession/GCA_041222415.1/download?include_annotation_type=GENOME_FASTA&include_annotation_type=GENOME_GFF&include_annotation_type=RNA_FASTA
```
### Download `SRAtoolkit` for downloading SRAs of Rosa species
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
echo 'export PATH=$PATH:/lustre/isaac/proj/UTK0318/analysis/apokhrel/FinalProject/sratoolkit.3.1.1-ubuntu64/bin/prefetch' >> ~/.bashrc
source ~/.bashrc
```
### Download SRAs using `prefetch` and convert to fastq format using `fasterq-dump`
```
prefetch SRR6902063 & fasterq-dump SRR6902063 #Rosa chinensis
prefetch ERR11512316 & fasterq-dump ERR11512316 #Rosa rugosa
prefetch ERR13660022 & fasterq-dump ERR13660022 #Rosa canina
prefetch SRR13856758 & fasterq-dump SRR13856758 #Rosa moschata
```
### Quality check of the raw reads using FASTQC and fastplong
```
fastqc ERR11512316.fastq
```
**Fastplong**
Fastplong is especially used for processing long-reads data (nanopore, PacBio, cyclone etc.), (https://github.com/OpenGene/fastplong), which is based on `fastp` with much optimization specified for long-reads FASTQ data.
***

```
#!/bin/bash
#SBATCH -J fastplong 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00

fastplong -w 16 -i ERR11512316.fastq -o Trytrimmed_ERR11512316.fastq -a adapters.fasta
```
`adapters.fasta` is the fasta file containing the list of different adapters sequences to trim 
```
>Illumina Universal Adapter
AGATCGGAAGAG
>Illumina Small RNA 3' Adapter
TGGAATTCTCGG
>Illumina Small RNA 5' Adapter
GATCGTCGGACT
>Nextera Transposase Sequence
CTGTCTCTTATA
```

### Indexing the reference genome
```
minimap2 -t 4 -d GCF_002994745.2_RchiOBHm-V2_genomic.fna.mmi  GCF_002994745.2_RchiOBHm-V2_genomic.fna
```

### Run minimap2
Minimap2 is a versatile sequence alignment program that aligns DNA or mRNA sequences against a large reference database. It is especially used for mapping long-reads, however it has also been useful in mapping short-reads (someone did it for class project.
***
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 47 GCF_002994745.2_RchiOBHm-V2_genomic.fna.mmi Trytrimmed_ERR11512316.fastq > Trytrimmed_ERR11512316.sam
```
### Run `samtools` for getting the stats from mapping
```
#!/bin/bash
#SBATCH -J samtools
#SBATCH --nodes=1
#SBATCH --cpus-per-task=7
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mem=28G
#SBATCH --mail-type=END

module load samtools
samtools sort -m 4G -@ 6 -o Trytrimmed_ERR11512316.bam Trytrimmed_ERR11512316.sam
samtools flagstat Trytrimmed_ERR11512316.bam > Trytrimmed_ERR11512316.stats
```
### Index the sorted bam file and run `CuteSV` for SV calling
```
samtools index -@ 6 Trytrimmed_ERR11512316.bam
#!/bin/bash
#SBATCH -J cutesv 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00

eval "$(conda shell.bash hook)"
conda activate cutesv 
# Create output directory if it doesn't exist
mkdir -p cuteSV_tmp1
cuteSV \
--max_cluster_bias_INS 1000 \
--diff_ratio_merging_INS 0.9 \
--max_cluster_bias_DEL 1000 \
--diff_ratio_merging_DEL 0.5 \
--threads 10 \
--genotype \
Trytrimmed_ERR11512316.bam \
GCF_002994745.2_RchiOBHm-V2_genomic.fna \
Trytrimmed_ERR11512316.vcf \
./cuteSV_tmp1
```
### `SURVIVOR` for getting the stats from vcf file
```
SURVIVOR stats Trytrimmed_ERR11512316.vcf -1 -1 -1 Trytrimmed_ERR11512316.vcf.stats
```
### `Samtools` for generating plot for a specific deletion event in both the Rosa spp.
```
time samplot plot \
    -n R.rugosa R.canina \
    -b Trytrimmed_ERR11512316.bam \ #bam file for Rosa rugosa
      Trytrimmed_ERR13660022.bam \ #bam file for Rosa canina
    -o 4_R.rugosa_R.canina.png \
    -c NC_037089.1 \ #chromosome ID
    -s 48219514 \ #starting position of deletion
    -e 48313660 \ #ending position of deletion
    -t DEL
```
### Extract disease resistance genes from the gff3 annotation file of the reference genome
``` 
grep -i "disease resistance protein" GCF_002994745.2_RchiOBHm-V2_genomic.gff > disease_resistance.gff
```
Change the gff3 disease resistance file to bed format
```
cut -f 4,5,9 disease_resistance.gff > disease_resistance.bed
```
### Change the vcf file containing SVs to bed file using `bcftools` before overlapping
```
bcftools query -f '%CHROM\t%POS\t%END\n' Trytrimmed_ERR11512316.vcf > Trytrimmed_ERR11512316.bed
```
### `Bedtools` for generating the overlaps
`Bedtools` used for testing the correlation between different sets of genomic features.
***

```
bedtools intersect -a Trytrimmed_ERR11512316.bed -b disease_resistance.bed -wa -wb > Trytrimmed_ERR11512316.overlap.bed
```
Command for generating files containing unique genes in the disease resistance gene file

```
awk -F'\t' '{print $4}' Finaldisease_resistance.bed | grep -oP 'gene=\K[^;]+' | sort | uniq > unique_genes.txt
```

