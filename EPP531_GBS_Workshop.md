# Day 3: SAM File Filtering Lab

## Step 1: Make Alignment Filtering Directory
```
mkdir 2_Alignment_filter
cd 2_Alignment_filter
```
## Step 2: Remove and Sort Duplicates
GATK4 has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. 

Usage:
Tool: GATK4 MarkDuplicatesSpark
Input: Aligned .sam file from BWA Step
Output: sorted and duplicate removed .bam file

```
gatk \        
MarkDuplicatesSpark \
        -I Sample_aligned_reads.sam \
        -M Sample_metrics_dup.txt \
        -O Sample_sorted_dup_reads.bam
```

## Step 3: Alignment Metrices Using Picard
Here, we will use the .bam file generated in above step and the Reference Genome used in BWA step to generate alignment and insert size metrices.

Usage:
Tools: Picard Tools, Samtools
Input: sorted_dup_reads.bam; Reference Genome
Output: Merices Datafile and Histogram

```
java -jar picard.jar \
        CollectAlignmentSummaryMetrics \
        R=Reference.fa \
        I=Sample_sorted_dup_reads.bam \
        O=Sample_Alignment_metrics.txt

java -jar picard.jar \
CollectInsertSizeMetrics \
        INPUT=Sample_sorted_dup_reads.bam \
        OUTPUT=Sample_Insert_metrics.txt \
        HISTOGRAM_FILE=Sample_Histo_insert_size.pdf

samtools depth -a sorted_dedup_reads.bam > Sample_depth.txt
```
