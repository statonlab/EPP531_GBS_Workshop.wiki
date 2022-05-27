[SnpEff](https://pcingola.github.io/SnpEff/se_introduction/) is a software package that allows you to annotate variant calling files (VCF) with gene information; this allows you to predict which SNPs are likely tied to major changes in protein function.

## Building a new database

I have previously added the genome information for both the Lab samples and the Homework samples, but it is important to know how to add a new genome. The general guideline to add a new genome to the `snpEff.config` file looks like this:

```
<my_species>.genome : <my_species>
```

Within the main snpEff directory, look for the `data` directory. If it is not there, create one; otherwise, go into the directory and create a directory for your species. (I.e. `mkdir Theobroma_cacao_criollo`) Within this directory, copy - not symbolic link - the following files for your genome with the following naming schemes:

* Genomic sequences (`cp /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacao_criollo_chr.v2.0.fna sequences.fa`)
* Gene annotations (`cp /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacaoV2_annot_annoted_clean.gff3 genes.gff`)
* CDS sequences (`cp /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacaoV2_annot_cds.fna cds.fa`
* Protein sequences (`cp /pickett_shared/teaching/EPP531_May2022/reference_genome/Theobroma_cacao/Theobroma_cacaoV2_annot_protein.faa protein.fa`)

Before you build the reference, **make sure the gene IDs match between your gene sequence files and the GFF3 file.** SnpEff is picky about this, and having the IDs as a sub-name within the fasta files will not suffice. If the names don't match, the command will fail and you won't get any annotation information for your SNPs. Do whatever it takes to make the gene names match.

For this project, the gene names in the CDS and Protein files did not match upon download. The CDS gene names contained `_t` for transcript, and the protein gene names contained `_p` for protein. I corrected the protein file to match using `vim`'s `sed` functionality to replace every instance of `_p` in the protein file with `_t`:

```
:%s/_p/_t/g
```

SnpEff requires java to run; I loaded Java from spack to get it to run:

```
spack load openjdk@11.0.8_10%gcc@8.4.1
```

To build your genome's database, run the following command:

```
java -jar /pickett_centaur/software/snpEff/snpEff.jar build -gff3 -v Theobroma_cacao_criollo
```

If successful, snpEff will save sequences for each chromosome in your sequence file.

Alternatively, in the case of the fireant genome, the genome we used was already part of the SnpEff configuration file. Rather than going through the work we just did to add our version of the cacao genome, we can download the necessary files using the following command:

```
java -jar /pickett_centaur/software/snpEff/snpEff.jar download -v Solenopsis_invicta
```

## Running SnpEff

In your working directory, create `9_SnpEff`.

```
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Theobroma_cacao_criollo -csvStats All_SNP_SnpEff.csv -s All_SNP_SnpEff.html All_SNP_filtered.vcf > All_SNP_snpEff.vcf
java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Theobroma_cacao_criollo -csvStats All_Indel_SnpEff.csv -s All_Indel_SnpEff.html All_Indel_filtered.vcf > All_Indel_snpEff.vcf
```

## Optional: Running SnpSift

Once your VCF files are ready, you can play round with SnpSift and filter the files for any features of interest to you.

### Filter for features matching two values (Quality and Chromosome)

```
cat All_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( QUAL > 30 ) & ( CHROM = 'chr2' )" > snpEffFiltered_qualANDchr2.vcf
```

### Filter for features with a high impact

```
cat All_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "ANN[0].IMPACT has 'HIGH'" > snpEffFiltered_high.vcf
```

### Filter for features with a moderate or "modifier" impact

```
cat All_SNP_snpEff.vcf | java -jar /pickett_centaur/software/snpEff/SnpSift.jar filter "( ANN[0].IMPACT has 'MODERATE' ) | ( ANN[0].IMPACT has 'MODIFIER' )" > snpEffFiltered_highORnonsense.vcf
```