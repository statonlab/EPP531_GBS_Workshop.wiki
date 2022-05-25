Welcome to the day 2 of GBS workshop. Today, we will learn how to align our sequences using BWA (Burrows-Wheeler Alignment Tool) to the cacao genome.

## 1. BWA Alignment

Let's go to our personal directories and make a new directory -
```bash
# go to your personal analyses directory
/pickett_shared/teaching/EPP531_May2022/analyses/bkapoor

# make a new directory
mkdir 4_bwa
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
ln -s ../2_skewer/*trimmed*fastq .
```

We are ready to run bwa now. Load it using Spack -
```bash
spack load bwa
```
BWA will generate a SAM file. We can simultaneously convert it to a sorted BAM file using SAMtools. Let's also load that through spack.
```
spack load samtools@1.9%gcc@8.4.1
```
Run command -
```
bwa mem -t 6 \
cacao_genome_index/Theobroma_cacao_criollo_chr.v2.0.fna \
SRR7774156-trimmed-pair1.fastq \
SRR7774156-trimmed-pair2.fastq \
| samtools view -bSh \
| samtools sort  \
-@ 6 \
-o SRR7774156_sorted.bam
```

Generate stats on the bam file -
```
samtools flagstat SRR7774156_sorted.bam > SRR7774156_sorted.stats
```

What % of reads are mapped in your sample?

So,

```
spack load bc%gcc@8.4.1
# number of reads in pair1 and pair2 files
echo $(cat <trimmed_pair1.fastq> | wc -l)/2 | bc
# divide this number with the number provided by flagstat, that will be your % mapped reads
```

## 2. Adding Read Groups
Now, that we have created a sorted BAM file, we have to add read groups to this file. There is no formal definition of what a 'read group' is, however in practice this term refers to a set of reads that are generated from a single run of a sequencing instrument.  

Some programs require read groups to be present in the BAM files. Let's make a new directory -
```
cd /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav
mkdir 5_add_read_groups
```
Soft link the sorted BAM files -
```
ln -s ../4_bwa/*bam .
```
Run command on your sample file -
```
head -n1 /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/3_qc_trimmed_seqs/SRR7774171-trimmed-pair1.fastq | cut -f 1 -d ' '

# To load Java for Picard Tools
spack load /3gzrtef

java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
                AddOrReplaceReadGroups \
                I=SRR7774171_sorted.bam \
                O=SRR7774171_read_groups.bam \
                RGSM=SRR7774171 \
                RGLB=SRR7774171 \
                RGPL=illumina \
                RGPU=@SRR7774171.1
```
