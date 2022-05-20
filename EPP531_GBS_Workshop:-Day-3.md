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

rm -f *.bam
rename .bam.fix _fixed.bam *.fix

for f in `ls *.bam`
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
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/6_Alignment_filter/SRR7774156_sorted.bam

# Create a softlink of the Reference Genome
/pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna
```
## Step 2: Remove and Sort Duplicates
GATK4 has a combined tool to mark and sort duplicates called MarkDuplicateSpark tool. The sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. 

### Usage:

Tool: GATK4 MarkDuplicatesSpark

Input: Aligned .bam file from BWA Step

Output: sorted and duplicate removed .bam file

```
/pickett_centaur/software/gatk-4.2.6.1/gatk \ 
        MarkDuplicatesSpark \
        -I SRR7774156_sorted_fixed.bam \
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
        REFERENCE=Theobroma_cacao_criollo_chr.v2.0.fna \
        INPUT=SRR7774156_sorted_dup_reads.bam \
        OUTPUT=SRR7774156_Alignment_metrics.txt

java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \
    CollectInsertSizeMetrics \
        INPUT=SRR7774156_sorted_dup_reads.bam \
        OUTPUT=SRR7774156_Insert_metrics.txt \
        HISTOGRAM_FILE=SRR7774156_Histo_insert_size.pdf

samtools depth -a SRR7774156_sorted_dup_reads.bam > SRR7774156_depth.txt
```
