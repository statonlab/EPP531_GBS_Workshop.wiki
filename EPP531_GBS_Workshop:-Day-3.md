# Day 3: SAM File Filtering Lab

## Step 1: Make Alignment Filtering Directory
```
mkdir 6_Alignment_filter
cd 6_Alignment_filter

# To load Java for Picard Tools
spack load /3gzrtef

# To load Samtools
spack load /r67soln

# Create a softlink of the SAM file
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/bkapoor/5_bwa/SRR7774156_sorted.sam

# Create a softlink of the Reference Genome

```
## Step 2: Remove and Sort Duplicates
GATK4 has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. 

### Usage:

Tool: GATK4 MarkDuplicatesSpark

Input: Aligned .sam file from BWA Step

Output: sorted and duplicate removed .bam file

```
/pickett_centaur/software/gatk-4.2.6.1/gatk \        
    MarkDuplicatesSpark \
        -I SRR7774156_sorted.sam \
        -M SRR7774156_metrics_dup.txt \
        -O SRR7774156_sorted_dup_reads.bam
```

## Step 3: Alignment Metrices Using Picard
Here, we will use the .bam file generated in above step and the Reference Genome used in BWA step to generate alignment and insert size metrices.

### Usage:

Tools: Picard Tools, Samtools

Input: sorted_dup_reads.bam; Reference Genome

Output: Merices Datafile and Histogram

```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
    CollectAlignmentSummaryMetrics \
        REFERENCE=Reference.fa \
        INPUT=Sample_sorted_dup_reads.bam \
        OUTPUT=Sample_Alignment_metrics.txt

java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
    CollectInsertSizeMetrics \
        INPUT=Sample_sorted_dup_reads.bam \
        OUTPUT=Sample_Insert_metrics.txt \
        HISTOGRAM_FILE=Sample_Histo_insert_size.pdf

samtools depth -a sorted_dedup_reads.bam > Sample_depth.txt
```
