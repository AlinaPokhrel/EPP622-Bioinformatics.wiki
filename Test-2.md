### 1. Create a directory under /pickett_sphinx/teaching/EPP622_2024/test2/analysis
```
mkdir apokhrel
```
### 2. Create a new directory inside my 'apokhrel' directory for fastqc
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
Add read groups (RG) information and Index the sorted bam files with read groups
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
### 10. Generate gvcf file and combine them 
Generate gvcf files for all four samples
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
Make a new directory for combined vcfs
```
mkdir 5_gatk_vcfcombine
cd 5_gatk_vcfcombine
```
Symbolically link the reference genome and all the gvcf files to the new directory
```
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .