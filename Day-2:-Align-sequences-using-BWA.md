Welcome to the day 2 of GBS workshop. Today, we will learn how to align our sequences using BWA (Burrows-Wheeler Alignment Tool) to the cacao genome.

Let's go to our personal directories and make a new directory -
```bash
# go to your personal analyses directory
/pickett_shared/teaching/EPP531_May2022/analyses/bkapoor

# make a new directory
mkdir 5_bwa
```
Cacao reference genome has already been downloaded and saved here -
```bash
/pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao
```
Now, before aligning the sequences, we have to index the genome. That has already been done for you. Here is the command in case you need it -
```bash
bwa index <genome.fasta>
```
Let's make a new directory in which we can soft link our index files
```bash
mkdir cacao_genome_index
cd cacao_genome_index
ln -s ../../../../reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna* .
```
Now, back up one directory and soft link our trimmed sequences from day 1.
```bash
cd ..
ln -s ../3_skewer/*trimmed*fastq .
```

We are ready to run bwa now. Load it using Spack -
```bash
spack load bwa@0.7.17%gcc@8.4.1
```
Run command -
```
bwa mem -t 4 cacao_genome_index/Theobroma_cacao_criollo_chr.v2.0.fna SRR7774156-trimmed-pair1.fastq SRR7774156-trimmed-pair2.fastq > SRR7774156_aln.sam
```
Let's convert the sam file to bam and sort it, both the tasks in one command -
```
# first load samtools through spack
spack load spack load samtools@1.9%gcc@8.4.1

# convert and sort
samtools view -u SRR7774156_aln.sam | samtools sort -@ 4 -o SRR7774156_sorted.bam
```
