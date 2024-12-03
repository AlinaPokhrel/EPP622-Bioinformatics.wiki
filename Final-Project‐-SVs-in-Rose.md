### Worked in ISAAC
### Install all dependencies needed in the process of Structural variants analysis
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
Fastplong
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

### Indexing the reference genome
```
minimap2 -t 4 -d Rosachinensis_refgenome.mmi Rosachinensis_refgenome.fasta
```
### Run minimap2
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



/lustre/isaac/proj/UTK0318/analysis/apokhrel/FinalProject/extracted_files/ncbi_dataset/data/GCF_002994745.2
samtools flagstat ERR13660022_RCan.sam > ERR13660022_RCan.stats
samtools index -@ 6 ERR13660022_RCan.bam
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

12810750 ERR13660022_RCan.sam

SURVIVOR stats ERR11512316_RR.vcf -1 -1 -1 ERR11512316_RR.vcf.stats

grep -i "disease resistance protein" GCF_002994745.2_RchiOBHm-V2_genomic.gff > disease_resistance.gff



>Illumina Universal Adapter
AGATCGGAAGAG
>Illumina Small RNA 3' Adapter
TGGAATTCTCGG
>Illumina Small RNA 5' Adapter
GATCGTCGGACT
>Nextera Transposase Sequence
CTGTCTCTTATA





fastplong -w 16 -i SRR6902063.fastq -o Trytrimmed_SRR6902063.fastq -a adapters.fasta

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
samtools sort -m 4G -@ 6 -o ERR13660022_RCan.bam ERR13660022_RCan.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats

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
mkdir -p cuteSV_tmp

cuteSV \
--max_cluster_bias_INS 1000 \
--diff_ratio_merging_INS 0.9 \
--max_cluster_bias_DEL 1000 \
--diff_ratio_merging_DEL 0.5 \
--threads 10 \
--genotype \
Trytrimmed_ERR13660022.bam \
GCF_002994745.2_RchiOBHm-V2_genomic.fna \
Trytrimmed_ERR13660022.vcf \
./cuteSV_tmp

bcftools query -f '%CHROM\t%POS\t%END\n' Trytrimmed_ERR11512316.vcf > Trytrimmed_ERR11512316.bed

bedtools intersect -a Trytrimmed_ERR11512316.bed -b newdisease_resistance.bed -wa -wb > Trytrimmed_ERR11512316.overlap.bed

cut -f 4,5,9 disease_resistance.gff > disease_resistance.bed

bedtools intersect -a Trytrimmed_ERR11512316_with_ID.bed -b newresistance_genes.bed -wa -wb > overlap_with_ID.bed

./SURVIVOR stats /lustre/isaac/proj/UTK0318/analysis/apokhrel/FinalProject/Trytrimmed_ERR11512316.vcf -1 -1 -1 Trytrimmed_ERR11512316.vcf.stats

For second file:
module load samtools
samtools sort -m 4G -@ 6 -o Trytrimmed_ERR13660022.bam Trytrimmed_ERR13660022.sam
samtools flagstat Trytrimmed_ERR13660022.bam > Trytrimmed_ERR13660022.bam.stats
samtools index -@ 6 Trytrimmed_ERR13660022.bam

bcftools query -f '%CHROM\t%POS\t%END\n' Trytrimmed_ERR13660022.vcf > Trytrimmed_ERR13660022.bed

bedtools intersect -a Trytrimmed_ERR13660022.bed -b newdisease_resistance.bed -wa -wb > Trytrimmed_ERR13660022.overlap.bed

bedtools intersect -a Trytrimmed_ERR13660022.bed -b newdisease_resistance.bed -wa -wb > Trytrimmed_ERR13660022.overlap.bed

samplot
samplot vcf \
    --filter "SVTYPE == 'DEL' & SU >= 8" \
    --filter "SVTYPE == 'INV' & SU >= 5" \
    --vcf Trytrimmed_ERR13660022.vcf\
    -d Samplot_test/\
    -O png\
    --important_regions newdisease_resistance.bed\
    -b Trytrimmed_ERR13660022_RG.bam > Trytrimmed_ERR13660022.samplot_commands.sh


/pickett_shared/software/gatk-4.2.6.1/gatk \
	picard AddOrReplaceReadGroups \
	I=Trytrimmed_ERR13660022.bam \
    O=Trytrimmed_ERR13660022_RG.bam \
	RGSM=ERR13660022 \
	RGLB=ERR13660022 \
	RGPL=PACBIO \
	RGPU=ERR13660022

picard AddOrReplaceReadGroups \
    I=Trytrimmed_ERR13660022.bam \
    O=Trytrimmed_ERR13660022_RG.bam \
    --RGSM ERR13660022 \
	--RGLB ERR13660022 \
	--RGPL PACBIO \
	--RGPU ERR13660022


time samplot plot \
    -n R.rugosa R.canina \
    -b Trytrimmed_ERR11512316.bam \
      Trytrimmed_ERR13660022.bam \
    -o 4_R.rugosa_R.canina.png \
    -c NC_037089.1 \
    -s 48219514 \
    -e 48313660 \
    -t DEL

awk -F';' '{ 
    for (i=1; i<=NF; i++) { 
        if ($i ~ /ID=/ || $i ~ /gene=/ || $i ~ /product=/) { 
            printf "%s;", $i 
        } 
    } 
    printf "\n" 
}' newdisease_resistance.bed > Finaldisease_resistance.bed

grep "gene=" Finaldisease_resistance.bed | sed 's/.*gene=\([^;]*\).*/\1/' | sort | uniq -d

awk '$5 == "DEL" {count++} END {print count}' Trytrimmed_ERR13660022.overlap.bed

awk -F'\t' '{print $4}' Finaldisease_resistance.bed | cut -d'=' -f2 | sort | uniq | wc -l

awk -F'\t' '{print $4}' Finaldisease_resistance.bed | grep -oP 'gene=\K[^;]+' | sort | uniq > unique_genes.txt

