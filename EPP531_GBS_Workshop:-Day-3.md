# Day 3: SAM File Filtering Lab

## Pre-Processing: Add Read Groups to BAM file.

```
for f in *.bam
do
        e=$( basename $f | sed 's/_sorted.bam*//g' )
        l=$(head -n1 /pickett_shared/teaching/EPP531_May2022/raw_data/Theobroma_cacao/${e}_1.fastq | cut -f 1 -d ' ')
        echo "f $f"
        echo "e $e"
        echo "l $l"
        
	java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
		AddOrReplaceReadGroups \
		I=$f \
		O=$f.fix \
		RGSM=$e \
		RGLB=$e \
		RGPL=illumina \
		RGPU=$l
done

mv $f.fix ${e}_sorted_rg.bam

for f in `ls *_rg.bam`
do
	samtools index $f
done
```

## Step 1: Make Alignment Filtering Directory
```
mkdir 6_Alignment_filter
cd 6_Alignment_filter

# To load Java for Picard Tools
spack load /3gzrtef

# To load Samtools
spack load /r67soln

# Create a softlink of the BAM file
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/5_add_read_groups/SRR7774171_read_groups.bam .

# Index your bam file
samtools index SRR7774171_read_groups.bam

# Create a softlink of the Reference Genome
ln -s /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna
```
## Step 2: Remove and Sort Duplicates
GATK4 has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. 

### Usage:

Tool: GATK4 MarkDuplicatesSpark

Input: Aligned .bam file from BWA Step

Output: sorted and duplicate removed .bam file

```
/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \
        -I SRR7774171_read_groups.bam \
        -M SRR7774171_metrics_dup.txt \
        -O SRR7774171_sorted_dup_reads.bam
```

## Step 3: Alignment Metrices Using Picard
Here, we will use the .bam file generated in above step and the Reference Genome used in BWA step to generate alignment and insert size metrices.

### Usage:

Tools: Picard Tools, Samtools

Input: sorted_dup_reads.bam; Reference Genome

Output: Merices Datafile and Histogram

```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar CollectAlignmentSummaryMetrics \
        R=Theobroma_cacao_criollo_chr.v2.0.fna \
        INPUT=SRR7774171_sorted_dup_reads.bam \
        OUTPUT=SRR7774171_Alignment_metrics.txt

```

## Step 4: Make Variant Calling Directory
```
mkdir 7_Variant_calling
cd 7_Variant_calling

screen -S var_cal

# To load Java
spack load /3gzrtef

# To load Samtools
spack load /r67soln

# Get the soft link for sorted and duplicate removed BAM file
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/6_Alignment_filter/SRR7774171_sorted_dup_reads.bam

# Create a softlink of the Reference Genome
ln -s /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna

# Prepare Reference for GATK
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R Theobroma_cacao_criollo_chr.v2.0.fna
samtools faidx Theobroma_cacao_criollo_chr.v2.0.fna
```

## Step 5: Calling Variant
The first time we call variants to use it as an input for "Base Recalibration"

Usage:

Input: Sample_sorted_dup_reads.bam; Reference Genome

Output: Variant_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \ 
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -I SRR7774171_sorted_dup_reads.bam \
        -O SRR7774171_Variant_raw.vcf
```
