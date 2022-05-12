# Day 4: Variant Calling

## Step 1: Make Alignment Filtering Directory
```
mkdir 3_Variant_calling
cd 3_Variant_calling

# To load Java for Picard Tools
spack load /3gzrtef
spack load samtools
ln -s Sample_sorted_dup_reads.bam
```

## Step 2: Calling Variant
The first time we call variants to use it as an input for "Base Recalibration"

Usage:

Input: Sample_sorted_dup_reads.bam; Reference Genome

Output: Variant_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \ 
        -R Reference.fa \
        -I Sample_sorted_dup_reads.bam \
        -o Variant_raw.vcf
```

## Step 3: Extracting SNPs and Indels
Separate out Indels and SNPs for further processing 

Usage:

Input: Variant_raw.vcf; Reference Genome

Output: SNP_raw.vcf, Indel_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Reference.fa \
        -V Variant_raw.vcf \
        -selectType SNP \
        -o SNP_raw.vcf


/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Reference.fa \
        -V Variant_raw.vcf \
        -selectType INDEL \
        -o Indel_raw.vcf
```

## Step 4: Filter SNPs and Indels
The filter parameters used here are default recommended by Broad Institute. 

Usage:

Input: SNP_raw.vcf; Indel_raw.vcf; Reference Genome

Output: SNP_filtered.vcf, Indel_filtered.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Reference.fa \
        -V SNP_raw.vcf \
        -O SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum_filter" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum_filter" -filter "ReadPosRankSum < -8.0"


/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Reference.fa \
        -V Indel_raw.vcf \
        -O Indel_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

## Step 5: Remove Filtered Variants
Only Keep variants that passed our filter.

Usage:

Input: SNP_filtered.vcf, Indel_filtered.vcf

Output: BR_SNP_filtered.vcf, BR_Indel_filtered.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SNP_filtered.vcf \
        -O BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V Indel_filtered.vcf \
        -O BR_Indel_filtered.vcf
```

## Step 6: Base Recalibration
Recalibrate Base quality predicted by the sequencing machine.

Usage:

Input: BR_SNP_filtered.vcf; BR_Indel_filtered.vcf; Reference Genome; Sample_sorted_dup_reads.bam

Output: Recalibration_data.table

```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R Reference.fa \
        -I Sample_sorted_dup_reads.bam \
        --known-sites BR_SNP_filtered.vcf \
        --known-sites BR_Indel_filtered.vcf \
        -O Recalibration_data.table
```
## Step 7: Apply Base Recalibration
Recalibrate BAM file for variant calling

Usage:

Input: Recalibration_data.table; Reference Genome; Sample_sorted_dup_reads.bam

Output: BR_reads.bam

```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R Reference.fa \
        -I Sample_sorted_dup_reads.bam \
        -bqsr Recalibration_data.table \
        -O BR_reads.bam 
```

## Step 8: Variant Calling

Usage:

Input: BR_reads.bam; Reference Genome

Output: BR_Variant_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R Reference.fa \
        -I BR_reads.bam \
        -o BR_Variant_raw.vcf
```

## Step 9: Re-extract SNPs and Indels
Usage:

Input: BR_Variant_raw.vcf; Reference Genome

Output: BR_SNP_raw.vcf; BR_Indels_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Reference.fa \
        -V BR_Variant_raw.vcf \
        -selectType SNP \
        -o BR_SNP_raw.vcf
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Reference.fa \
        -V BR_Variant_raw.vcf \
        -selectType INDEL \
        -o BR_Indels_raw.vcf
```

## Step 10: Re-filter SNPs and Indels
Usage:

Input: BR_SNP_raw.vcf; BR_Indels_raw.vcf; Reference Genome

Output: SNP_Filtered_Final.vcf; Indel_Filtered_Final.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \       
        -R Reference.fa \
        -V BR_SNP_raw.vcf \
        -O SNP_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum_filter" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum_filter" -filter "ReadPosRankSum < -8.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \        
        -R Reference.fa \
        -V BR_Indels_raw.vcf \
        -O Indel_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

## Step 11: SnpEff (Day 5)
