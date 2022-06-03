# Welcome to the EPP531 GBS Workshop (May 2022)
The purpose of this wiki page is to provide a resource for students and instructors for the Genotype by Sequencing Workshop.

Catalog Information: EPP 531

Dates: May 23rd-27th, 9 am to 11:30 am

Location: Ag Campus, PBB 160

For registered students, please review [the syllabus](https://docs.google.com/document/d/1C1BvlK4PY7khxRTWcluJG3oecmOU3fXRhAho7Xg4Pnk/edit?usp=sharing), which contains important information on **attendance and grading.**

## Modality - Zoom/Videos
We will host recordings of all classes for anyone who is unable to attend class or wishes to review the material at a later time. The recordings of the classes will be posted below.

[Zoom Recordings for EPP 531 Lectures](https://drive.google.com/drive/folders/1lHFQ1rsZv1bmdi4WD8NECKYaDqp5Vud-?usp=sharing)

* Day 1: [Part 1 Link](https://drive.google.com/file/d/18Ysc-l-5rCyOWIYq-2hr3kG9cHOxc3eH/view?usp=sharing), [Part 2 Link](https://drive.google.com/file/d/1J-S1cdxJqdDYbHDCgktf1O5SNcOiN3Ab/view?usp=sharing)
* Day 2: [Link](https://drive.google.com/file/d/1Rc9sDttRDIsDIiJOE7k5JtAWNd-L7cp_/view?usp=sharing)
* Day 3: [Link](https://drive.google.com/file/d/1s11juNJK7Nkx9RqhC9Eq-Ekpl45aKv4J/view?usp=sharing)
* Day 4: [Link](https://drive.google.com/file/d/1Czctg8QtkLDrNBneZxjaYU1xSaUCDSJQ/view?usp=sharing)
* Day 5: [Link](https://drive.google.com/file/d/1oqdqZj52Qx_-97FZ0it57EX8UEgtvDiV/view?usp=sharing)

## Introduction
This one-credit course meets for a single week. The overall goal of this section is to teach the importance of Genotyping by Sequencing analysis. Students will learn what GBS is, how to design a GBS analysis, how to go from reads to SNP data, and how to contextualize the SNP data.

## Prerequisites
Proficiency in using the command line is required to get the most out of this course. We strongly recommend having taken our [RNASeq Workshop](https://github.com/statonlab/EPP_575_RNASeq_Workshop/wiki) prior to registering for this course or having other command line exposure.

**Students are responsible for bringing their laptops to class each day.**

## Software
We will use the following software in this class to process reads. While we picked what we consider to be respected community standards, each step of the pipeline has many viable alternatives, as we will discuss during the class.

* [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - Examine read quality metrics
* [Skewer](https://github.com/relipmoc/skewer) - Trim adapters and low quality bases from reads
* [BWA](http://bio-bwa.sourceforge.net/) - Align DNA reads to a reference genome
* [samtools](http://www.htslib.org/) - Manipulate sam/bam files, light weight alignment viewer
* [IGV](https://www.broadinstitute.org/igv/) - Sophisticated alignment viewer
* [Picard](https://broadinstitute.github.io/picard/) - Manipulate VCF format files
* [GATK](https://gatk.broadinstitute.org/hc/en-us) - Identify sequence variation in germline DNA data
* [SnpEff](https://pcingola.github.io/SnpEff/) - Annotate sequence variation and predict functional impact
* [Stacks](https://catchenlab.life.illinois.edu/stacks/) - Call variants for samples without a reference

## Instructors
This course has been designed and will be taught by a group of students, staff, and faculty at UT:
* [Meg Staton](http://taes.utk.edu/dynamic/show_person.asp?which=6491), Associate Professor, Entomology and Plant Pathology
* Matthew Huff, Research Associate in Bioinformatics, Entomology and Plant Pathology
* Lav Yadav, Postdoctoral Scholar, Entomology and Plant Pathology
* Tara Rickman, Research Associate, Entomology and Plant Pathology
* Beant Kapoor, PhD student in Entomology and Plant Pathology

### Guest Instructors

* Bode Olukolu, Assistant Professor, Entomology and Plant Pathology
* Troy Rowan, Assistant Professor, Animal Science

## Code of Conduct
We value the participation of every member of the scientific community and want all attendees to have an enjoyable and fulfilling experience. Accordingly, all attendees are expected to show respect and courtesy to others. Any concerns should be emailed directly to Meg Staton.


## Schedule

### Day 1: Monday, May 23

|**Material**|**Instructor**|
|:-|:-|
|9:00 - [Syllabus](https://docs.google.com/document/d/1C1BvlK4PY7khxRTWcluJG3oecmOU3fXRhAho7Xg4Pnk/edit?usp=sharing)|Meg|
|9:15 - Introduction and [UTIACR Orientation](https://docs.google.com/presentation/d/1exKbbO2W8mYisBG-3DMbvAZWMk2_ULXD9Org6KGMAsA/edit?usp=sharing)|Matt|
|9:30 - [Slides - Intro to GBS and SNP Calling](https://docs.google.com/presentation/d/1qNm-qDBcjEY60IHxf6MTPGeP-Dsnygw7ZzjcMtMcvU8/edit?usp=sharing)|Matt, Lav|
|Discussion - GBS Licensing|Bode|
|10:15 - Break||
|10:30 - [Slides](https://docs.google.com/presentation/d/1JvrFhL_pUGi4UfK_MYaSyGcTRKxGgXUK/edit?usp=sharing&ouid=105960712942671410972&rtpof=true&sd=true) - Quality Assessment and Trimming|Beant|
|11:00 - [Lab](https://github.com/statonlab/EPP531_GBS_Workshop/wiki/Day-1:-Quality-Assessment-and-Trimming) - Quality Assessment and Trimming|Beant|

[Day 1 Quality Assessment and Trimming Lecture and Lab](https://drive.google.com/file/d/1J-S1cdxJqdDYbHDCgktf1O5SNcOiN3Ab/view?usp=sharing)  
[[Day 1 Homework]]

---

### Day 2: Tuesday, May 24

Goals:
* Discuss differences between RNA and DNA reads, and how alignment programs for each will differ.
* Discuss SAM/BAM formats, and focus on mapping statistics. Specifically, how does BWA handle multi-mapping reads?
* Learn how to run multiple jobs at once without using more resources than needed.
* Discuss SNPs and Heterozygosity on IGV’s terms.

|**Material**|**Instructor**|
|:-|:-|
|9:00 - [Slides](https://docs.google.com/presentation/d/1IfaEgW30JS3KMBjP1HoMis7vWxnSRMm9/edit?usp=sharing&ouid=105960712942671410972&rtpof=true&sd=true) - BWA Alignment |Beant|
|9:30 - [Lab](https://github.com/statonlab/EPP531_GBS_Workshop/wiki/Day-2:-Read-Mapping) - BWA Alignment|Beant|
|10:00 - [Slides - “For” looping - scaling up scripts](https://docs.google.com/presentation/d/12k3f6-RaOhZfDiu3gJ7ANfso1yNgz3rEgD-oOW5tcOw/edit?usp=sharing)|Matt|
|10:30 - [Slides - IGV](https://docs.google.com/presentation/d/1D3iVpS3HXmp13k3sLh2jZlCseLrFMTkT0anOGz8n84k/edit?usp=sharing)|Matt|
|11:00 - [[Lab - IGV]]|Matt|

[[Day 2 Homework]]

---

### Day 3: Wednesday, May 25

Goals:
* Discuss common software used for SNP calling (GATK) and filtering of SNP call sets in VCF format (PicardTools).

   * Cover statistics related to false positives/ false negatives

* Review the file format of VCF/GVCF files and how to interpret the data stored in each column.


|**Material**|**Instructor**|
|:-|:-|
|9:00 - [Slides - PicardTools/GATK Part 1: Introduction to Statistics](https://docs.google.com/presentation/d/1VGPrT8kGzOlolB1niUf-zV5N4t-rCY-0/edit#slide=id.p1) |Matt, Tara, Lav|
|10:30 - [Lab - First Steps](https://github.com/statonlab/EPP531_GBS_Workshop/wiki/EPP531_GBS_Workshop:-Day-3)|Tara and Lav|
|11:00 - [Slides - Introduction to VCF/GVCF Format](https://docs.google.com/presentation/d/1ddfxQdLbh2T5BpsY_rB93EE6Pgntws0c/edit#slide=id.p1) |Matt and Tara|

[[Day 3 Homework]]


---

### Day 4: Thursday, May 26

* Lab: Perform SNP calling and filtering pipeline on the dataset used thus far.

   * Using PicardTools and GATK pipeline for SNP calling and filtering

|**Material**|**Instructor**|
|:-|:-|
|9:00 - [Slides - PicardTools/GATK Part 2: Variant Calling and Filtering](https://docs.google.com/presentation/d/1889WgPCICu_kvqvTkX15WijVaeFHAwTJ/edit#slide=id.p1) |Matt, Tara, Lav|
|10:30 - [Lab - Variant Calling](https://github.com/statonlab/EPP531_GBS_Workshop/wiki/EPP531_GBS_Workshop:-Day-4)|Lav and Matt|
|11:00 - [lcWGS and Imputation](https://drive.google.com/file/d/1qaAN61JasnrqV5MhPSVVb0Tm0MwnvqqB/view?usp=sharing)|Troy|

HW: Run assigned read set through GATK HaplotypeCaller (pre-combining the samples). Continue documentation. Put your # of SNPs and # of INDELs before and after filtering in [this sheet](https://docs.google.com/spreadsheets/d/1RY3Pg278EEPyOH1yyOiZz70zv_gw2YPVS2s-ldeOUyU/edit#gid=0). 

---

### Day 5: Friday, May 27

|**Material**|**Instructor**|
|:-|:-|
|9:00 - [Slides - Downstream Analyses (GWAS and QTLs)](https://docs.google.com/presentation/d/11ggA3GmN4jK0FQF2PxoWtuUbc9XFo2Of/edit#slide=id.p3) |Lav, Tara|
|9:30 - [Slides - SnpEff Variant Annotation](https://docs.google.com/presentation/d/1bVDe6s7CSHucpqE1p5aWsn9lQfA3Wvkra1_bIa9puaQ/edit?usp=sharing)|Matt|
|10:00 - [[Lab - SnpEff]]|Matt|

HW: Run assigned read set through SnpEff

---

