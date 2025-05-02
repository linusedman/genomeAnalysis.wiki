# Overview of the project
## Introduction
The paper chosen for this project is RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum (Zhang _et al._ 2017). Zhang _et al._ (2017) identified genes essential to the pathogenesis of _E. faecium_ and concluded that these genes where primarily associated with carbohydrate metabolism and nucleotide biosynthesis.
In this project I aim to perform similar analyses, using raw data from the paper, as was performed in Zhang _et al._ (2017). 

## Goals
* Assemble the genome of the vancomycin‐resistant _E. faecium_ strain E745 using PacBio long-reads and both Illumina short-reads and Nanopore long-reads

* Perform a differential expression analysis between rich medium (BHI) and heat-inactivated human serum

* Identify plasmids in the genome assembly


## Samples and datatypes
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b8c84acb-7fff-5b86-751c-0b6c76ea6605"><div dir="ltr" style="margin-left:0pt;" align="left">
Data type | Sample | Tool
-- | -- | --
DNA-seq | _E. faecium_ strain E745 (genome sequencing) | PacBio
DNA-seq | _E. faecium_ strain E745 (genome sequencing) | Illumina
DNA-seq | _E. faecium_ strain E745 (genome sequencing) | Nanopore
RNA-seq | _E. faecium_ strain E745 grown in BHI and heat-inactivated human serum | Illumina

</div></b>


# Analyses roadmap

## DNA-seq data preprocessing
* Illumina
   * FastQC - assess quality metrics (per-base quality, GC content, adapters)
   * Trimmomatic - remove adapters, trim low-quality bases and crop reads as needed
* PacBio - no preprocessing
* Nanopore - no preprocessing
## Genome assembly
### Long-read assembly
   * Canu - generate assembly using PacBio long-reads

### Short- and long-read assembly
   * Spades - generate assembly using both Illumina short-reads and Nanopore long-reads
## Assembly evaluation
* QUAST - compute assembly metrics such as N50, total length, and number of contigs

## Structural and functional annotation
* Prokka -  predict genes, rRNAs, tRNAs and other features

## Synteny comparison
* MUMmerplot - generate dot plots
* ACT - visual pairwise comparisons to examine synteny and detect rearrangements


## RNA-seq data preprocessing
* FastQC - assess quality metrics (per-base quality, GC content, adapters)
* Trimmomatic - remove adapters, trim low-quality bases and crop reads as needed

## RNA-seq reads alignment
* BWA - map the RNA-seq reads to the assembled genome.

## Post-mapping analyses
* SAMtools - sorting and indexing the BAM-files from the RNA-alignment

## Differential expression analysis
* HTSeq - count reads per gene using HTSeq from the aligned RNA-Seq BAM file

* DESeq2 - perform differential expression analysis, comparing conditions (BHI vs. human serum) and identifying significantly regulated genes

## Plasmid identification

* Examine Assembly Metrics
  Review assembly output for contigs with distinct GC content or size that suggest plasmid origin


* BLASTn - compare candidate contigs against NCBI Genbank database to identify similarity with known plasmid sequences


* Validation
Check for typical features of plasmids (e.g. origin of replication) and use visualization tools to confirm circularity (IGV and/or MUMmerplot)

# Time frame
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f20a6115-7fff-d38e-ae93-41621e7ab0c1"><div dir="ltr" style="margin-left:-69.75pt;" align="left">
Day | Time | Process | Status | Data type | Software | Estimated time
-- | -- | -- | -- | -- | -- | --
28/3 | 2 h | Intro seminar | Completed | - | - | 2 h
1/4 | 1.5 h | Github workshop | Completed | - | GitHub | 4 h
1/4-3/4 | 10 h | Project planning | Completed | - | GitHub | 10 h
7/4 | 0.5 h | Revise project plan  | Completed | - | GitHub | 1 h
7/4 | 1.7 h (4 cores) | Assembly | Completed | PacBio (FASTQ) | Canu | ~ 4.5 h (1 core)
7/4 | 1 min | Reads quality control | Completed | Illumina (FASTQ) | FastQC | ~ 10 min / file
7/4 | 4 min (4 cores) | Reads preprocessing | Completed | Illumina (FASTQ) | Trimmomatic | ~ 50 min / file
7/4 | 1 min | Reads quality control post-trimming | Completed | Illumina (FASTQ) | FastQC | ~ 10 min / file
10/4 | 4.5 min (8 cores) | Second assembly | Completed | Illumina (FASTQ), Nanopore (FASTA) | Spades | ~ 2 h (1 core)
14/4 | 5 min / file (8 cores) | Assembly evaluation | Completed | Both assemblies (FASTA) | QUAST | < 15 min (1 core) / file
22/4 | 3.5 min | Structural and functional annotation | Completed | Highest quality assembly (FASTA) | Prokka | < 5 min (1 core) / file
25/4 |  10 s | Synteny comparison | Completed | Highest quality assembly (FASTA), _E. faecium_ genome (FASTA) | MUMmerplot & ACT | < 5 min (1 core) / ?
25/4 |   | Reads quality control | In progress | Illumina RNA-seq (FASTQ) | FastQC | ~ 10 min / file
25/4 |   | Reads preprocessing | Incompleted | Illumina paired-end reads (FASTQ) | Trimmomatic | ~ 50 min / file
25/4 |   | Reads quality control post-trimming | Incompleted | Illumina paired-end reads (FASTQ) | FastQC | ~ 10 min / file
28/4 |   | Alignment | Incompleted | Illumina paired-end reads (FASTQ), Final assembly (FASTA) | BWA | ~ 30 min (1 core)
28/4 |   | Post-mapping analyses | Incompleted | Alignment (BAM) | SAMtools | ?
2/5 |   | Differential expression - read counting | Incompleted | Illumina paired-end reads (FASTQ), Post-mapped alignment (BAM) | Htseq | ~ 2-7 h (1 core)
9/5 |   | Differential expression - gene identification | Incompleted | Read counts(CSV) | DESeq2 | ?
14/5 |   | Plasmid Identification - database comparison | Incompleted | Final assembly (FASTA) | BLASTn | ?
15/5 |   | Plasmid Identification - visualization | Incompleted | Final assembly (FASTA) | IGV & MUMmerplot | ?
15/5-23/5 |   | Finalising Wiki | Incompleted | - | GitHub | 8 h
15/5-27/5 |   | Project presentation - making presentation | Incompleted | - | PowerPoint | 8 h
28/5 |   | Project presentation - presentation | Incompleted | - | - | 10 + 5 min

</div></b>

# Data management plan

## Naming convention
All files will be named with descriptive names without spaces, punctuation, accents or random letter cases. Numbers and dates will keep to the ISO 8601 standard.

## Directory layout
The data will be structured into 3 main directories: _analyses_, _code_ and _data_
* _analyses_ will be structured into different subdirectories (one for each analysis) starting with a number to ensure correct ordering for each analysis step (e.g. 01_preprocessing). These subdirectories will contain the files (e.g. log files) produced by the analysis but not the data files.
* _code_ will be the only directory with version control while the other 2 directories are excluded using a .gitignore file. This directory will contain all scripts and commands used during the project with the scripts being divided into subdirectories like in _alalyses_.
* _data_ will contain the data used (with corresponding metadata) and produced by the different analyses with one subdirectory for each analysis step like in _analyses_ and _code_.  The large data files will not be stored with the directory itself but stored using symbolic links to save storage space.

