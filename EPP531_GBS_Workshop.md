# Day 3: SAM File Filtering Lab

## Step 1: Remove and Sort Duplicates
GATK4 has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. 

Usage:
Tool: GATK4 MarkDuplicatesSpark
Input: Aligned .sam file from BWA Step
Output: sorted and duplicate removed .bam file

```
gatk \        
MarkDuplicatesSpark \
        -I aligned_reads.sam \
        -M metrics_dup.txt \
        -O sorted_dup_reads.bam
```
