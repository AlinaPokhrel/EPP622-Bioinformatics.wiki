### 1. Create a directory under /pickett_sphinx/teaching/EPP622_2024/test2/analysis
```
mkdir apokhrel
```
### 2. Create a new directory inside my 'apokhrel' directory for fastqc
`FastQC` is a quality control tool for raw sequencing data generated from high throughput sequencing pipelines. It provides an overview of basic quality control metrices.
***

```
mkdir 1_fastqc
```
### 3. Create a soft link to the raw data in '1_fastqc' directory
```
cd 1_fastqc
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data . 
```
### 4. Run the program 'fastqc' for quality check 
Load `fastqc` using spack
```
spack load fastqc
```
Run `fastqc` for all the fastq files using loop and save the output in the current directory `-o .`
```
for files in ./raw_data/*.fastq
do
fastqc $files -o .
done
```
Download all four fastqc outputs (.html) to the local
```
scp apokhrel@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/apokhrel/1_fastqc/\*html /users/alinapokhrel/desktop
```
I have attached the top screenshot for one of the output files.  
<img width="1512" alt="Screenshot 2024-10-01 at 12 55 23 AM" src="https://github.com/user-attachments/assets/2b36d852-60eb-4076-911a-851b2355df16">
### 5. Run `skewer` for trimming the fastq files
`Skewer` is an adapter trimmer for NGS data.
***

Create softlink to the raw fastq files
```
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data . 
```
Run `skewer` for all files on loop
```
for f in ./raw_data/*fastq
do
	BASE=$( basename $f | sed 's/.fastq//g')
	echo $BASE

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$f -o $BASE 
done
```
Moved the trimmed fastq files to the 1_fastq directory to run `fastqc`
```
mv ./*.fastq ../1_fastqc/
```
### 6. Run `fastqc` for the trimmed files
```
spack load fastqc
```
```
for files in ./*.fastq
do
fastqc $files -o .
done
```
### 7. Download trimmed_fastqc.html files to the local
``` 
scp apokhrel@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/apokhrel/1_fastqc/\*trimmed_fastqc.html /users/alinapokhrel/desktop
```
### 8. BWA alignment
`Burrows-Wheeler Aligner (BWA)` is a software package that aligns short DNA/RNA sequences to a longer reference genome. 
***

Create a new directory for BWA
```
mkdir 3_bwa
cd 3_bwa
```
Create a new directory within 3_bwa directory (called solenopsis_genome_index)for S. invicta reference genome and index files.
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
```
Symbolically link the S. invicta reference genome and index files
```
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```
Symbolically link the trimmed fastq files to the 3_bwa directory.
```
cd ../
ln -s ../1_fastqc/*trimmed.fastq .
```
Load `bwa` and `samtools` using `spack`
```
spack load bwa
spack load samtools@1.15.1
```
Map the trimmed files to the reference genome
```
for f in *trimmed.fastq
do
    # Extract the base name (without extension)
    BASE=$(basename "$f" .fastq)

    # Run BWA and SAMtools with a proper pipeline
    bwa mem -t 3 \
    solenopsis_genome_index/'solenopsis_invicta_genome.fa.gz' \
    "$f" | samtools sort -@ 3 -m 4G -o "${BASE}_sorted.bam"
done

```
Extract the stats from sorted.bam file to a new file
```
for f in *_sorted.bam; do
    samtools flagstat "$f" > "${f%.bam}.stats"
done
```
### 9. Run `GATK` for variant calling 
`Genome Analysis Toolkit (GATK)` is a software package used to analyse NGS data for various genomic studies including identifying variants.
***

Make a new directory for GATk
```
mkdir 4_gatk
cd 4_gatk
```
At first, add read groups (RG) information and Index the sorted bam files with read groups
```
spack load openjdk@11.0.8_10
spack load samtools@1.15.1

for BAM in *_sorted.bam; do
	SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.bam$//')
	/pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
			--INPUT $BAM \
			--OUTPUT ${SAMPLENAME}_sorted.RG.bam \
			--RGSM $SAMPLENAME \
			--RGLB $SAMPLENAME \
			--RGPL ILLUMINA \
			--RGPU $SAMPLENAME

	samtools index ${SAMPLENAME}_sorted.RG.bam
done
```
Run `GATK` to generate the vcf file
```
for BAM in *_sorted.RG.bam; do
SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.RG.bam$//')
/pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx4G" \
	HaplotypeCaller \
	-R solenopsis_invicta_genome.fa.gz \
	-I $BAM \
	-O ${SAMPLENAME}_NC_052664.1.vcf \
	-bamout ${SAMPLENAME}_sorted_NC_052664.1.RG.realigned.bam \
	-L NC_052664.1
done
```
Generate a GVCF file for all four samples with `HaplotypeCaller`.

```
for BAM in *_sorted.RG.bam; do
SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.RG.bam$//')
/pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx4G" \
	HaplotypeCaller \
	-R solenopsis_invicta_genome.fa.gz \
	-I $BAM \
	-O ${SAMPLENAME}.g.vcf \
	-ERC GVCF
done
```

### 10. Combine gvcf files
Make a new directory for gvcf
```
mkdir 5_gatk_vcfcombine
cd 5_gatk_vcfcombine
```
link the reference genome and gvcf files
```
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) . #reference
ln -s /pickett_sphinx/teaching/EPP622_2024/test/analysis/apokhrel/4_gatk/*.g.vcf . #gvcffiles
```
Combine all gvcf files
Create the sample list of all four samples first
```
ls *.g.vcf > sample.list
```
Run CombineGVCFs
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf
```
### 11. Perform GATK variant filtration to filter out the variant sites that may not be real
Make a new directory
```
mkdir 6_variantfilter
cd 6_variantfilter
```
Link the reference genome and the combined vcf
```
ln -s $(readlink -e ../5_gatk_vcfcombine/solenopsis_invicta_genome*) . #references
ln -s $(readlink -e ../5_gatk_vcfcombine/solenopsis_combined.g.vcf*) .
```
Run `GATk variant filtreation` to filter the SNPs and INDELs. This tool marks the sites that do not pass (does not remove them)
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.GATKfilters.vcf \
	--filter-name "QD_filter" --filter-expression "QD < 2.0" \
	--filter-name "FS_filter" --filter-expression "FS > 60.0" \
	--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
	--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
	--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
	--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```
Use `bcftools` to see the sites that passed the filtration
```
spack load bcftools
bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt
```


