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
### 4. Run the program 'fastqc'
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
