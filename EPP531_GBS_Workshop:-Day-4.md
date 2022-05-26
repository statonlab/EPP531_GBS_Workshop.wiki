```
/pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/7_Variant_calling/All_SNP_Filtered_Final.vcf
/pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/7_Variant_calling/All_Indel_Filtered_Final.vcf

```
# Day 4: Variant Calling

## Step 1: Make Variant Calling Directory
```
mkdir 7_Variant_calling
cd 7_Variant_calling

# To load Java
spack load /3gzrtef

# To load Samtools
spack load /r67soln

# Get the soft link for sorted and duplicate removed BAM file
ln -s /pickett_shared/teaching/EPP531_May2022/analyses/lavyadav/6_Alignment_filter/SRR7774156_sorted_dup_reads.bam

# Create a softlink of the Reference Genome
ln -s /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna

# Prepare Reference for GATK
/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R Theobroma_cacao_criollo_chr.v2.0.fna
samtools faidx Theobroma_cacao_criollo_chr.v2.0.fna
```

## Step 2: Calling Variant
The first time we call variants to use it as an input for "Base Recalibration"

Usage:

Input: Sample_sorted_dup_reads.bam; Reference Genome

Output: Variant_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \ 
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -I SRR7774156_sorted_dup_reads.bam \
        -O SRR7774156_Variant_raw.vcf

```

## Step 3: Extracting SNPs and Indels
Separate out Indels and SNPs for further processing 

Usage:

Input: Variant_raw.vcf; Reference Genome

Output: SNP_raw.vcf, Indel_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V SRR7774156_Variant_raw.vcf \
        -select-type SNP \
        -O SRR7774156_SNP_raw.vcf


/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V SRR7774156_Variant_raw.vcf \
        -select-type INDEL \
        -O SRR7774156_Indel_raw.vcf
```

## Step 4: Filter SNPs and Indels
The filter parameters used here are default recommended by Broad Institute. 

Usage:

Input: SNP_raw.vcf; Indel_raw.vcf; Reference Genome

Output: SNP_filtered.vcf, Indel_filtered.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V SRR7774156_SNP_raw.vcf \
        -O SRR7774156_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum_filter" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum_filter" -filter "ReadPosRankSum < -8.0"


/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V SRR7774156_Indel_raw.vcf \
        -O SRR7774156_Indel_filtered.vcf \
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
        -V SRR7774156_SNP_filtered.vcf \
        -O SRR7774156_BR_SNP_filtered.vcf

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        --exclude-filtered \
        -V SRR7774156_Indel_filtered.vcf \
        -O SRR7774156_BR_Indel_filtered.vcf
```

## Step 6: Base Recalibration
Recalibrate Base quality predicted by the sequencing machine.

Usage:

Input: BR_SNP_filtered.vcf; BR_Indel_filtered.vcf; Reference Genome; Sample_sorted_dup_reads.bam

Output: Recalibration_data.table

```
/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -I SRR7774156_sorted_dup_reads.bam \
        --known-sites SRR7774156_BR_SNP_filtered.vcf \
        --known-sites SRR7774156_BR_Indel_filtered.vcf \
        -O SRR7774156_Recalibration_data.table
```
## Step 7: Apply Base Recalibration
Recalibrate BAM file for variant calling

Usage:

Input: Recalibration_data.table; Reference Genome; Sample_sorted_dup_reads.bam

Output: BR_reads.bam

```
/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -I SRR7774156_sorted_dup_reads.bam \
        -bqsr SRR7774156_Recalibration_data.table \
        -O SRR7774156_BR_reads.bam 
```

## Step 8: Variant Calling

Usage:

Input: BR_reads.bam; Reference Genome

Output: BR_Variant_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -I SRR7774156_BR_reads.bam \
        -O SRR7774156_BR_Variant_raw.g.vcf \
        -ERC GVCF
```

## Step 9: Joint Genotyping
## Merge VCFs
Here, we merge all the sample vcf files into one. It is recommended to run GenomicsDBImport per chromosome and then combine all the resulting vcf's with picard tools. Here's is an example with Chr1. For and while loop comes in handy here.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenomicsDBImport \
         -V SRR.g.vcf.gz \
         -V SRR.g.vcf.gz \
         -V SRR.g.vcf.gz \
         --genomicsdb-workspace-path my_database_chr1 \
         -L chr1
```

## Genotype GVCFs
This command does joint genotyping.  It will look at the available information for each site from both variant and non-variant alleles across all samples, and will produce a VCF file containing only the sites that it found to be variant in at least one sample.
```
/pickett_centaur/software/gatk-4.2.6.1/gatk GenotypeGVCFs \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V gendb://my_database_chr1 \
        -O Chr1_BR_Variant_raw.vcf

```

## Merge all chromosome level VCF file using Picard tools 
```
java -jar /pickett_centaur/software/picard-2.27.1/picard.jar GatherVcfs \
        I=Chr1_BR_Variant_raw.vcf \
        I=Chr2_BR_Variant_raw.vcf \
        I=Chr3_BR_Variant_raw.vcf \
        I=Chr4_BR_Variant_raw.vcf \
        I=Chr5_BR_Variant_raw.vcf \
        I=Chr6_BR_Variant_raw.vcf \
        I=Chr7_BR_Variant_raw.vcf \
        I=Chr8_BR_Variant_raw.vcf \
        I=Chr9_BR_Variant_raw.vcf \
        I=Chr10_BR_Variant_raw.vcf \
        I=ChrUn_random_BR_Variant_raw.vcf \
        O=All_merged_final.vcf
```

## Step 10: Re-extract SNPs and Indels
Usage:

Input: BR_Variant_raw.vcf; Reference Genome

Output: BR_SNP_raw.vcf; BR_Indels_raw.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type SNP \
        -O All_merged_final_SNP_raw.vcf
/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final.vcf \
        -select-type INDEL \
        -O All_merged_final_Indels_raw.vcf
```

## Step 11: Re-filter SNPs and Indels
Usage:

Input: BR_SNP_raw.vcf; BR_Indels_raw.vcf; Reference Genome

Output: SNP_Filtered_Final.vcf; Indel_Filtered_Final.vcf

```
/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \       
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_SNP_raw.vcf \
        -O All_SNP_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum_filter" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum_filter" -filter "ReadPosRankSum < -8.0"

/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \        
        -R Theobroma_cacao_criollo_chr.v2.0.fna \
        -V All_merged_final_Indels_raw.vcf\
        -O All_Indel_Filtered_Final.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"
```

## Step 12: SnpEff (Day 5)
