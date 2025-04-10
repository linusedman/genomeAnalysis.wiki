# DNA-seq data preprocessing
## Short-reads
The Illumina short-read data files were quality controlled using FastQC. From the reports it was clear that the files had already been preprocessed since there was no sign of any adapters and the quality seemed good. I choose to preprocess the reads and use the trimmed reads for the assembly. After trimming with Trimmomatic the quality was improved but the difference did not seem that substantial. 

## Long-reads
Neither the PacBio reads nor the Nanopore reads had to be preprocessed for the analyses. 

# Genome assembly
## Long-read Assembly
Using Canu the PacBio reads were assembled into ...
First time I used genome size 3.5m second time 3.1

## Short- and long-read assembly
Using Spades the Illumina short-reads and Nanopore long-reads were assembled into ...
First time I used the trimmed Illumina data and the second time the original data 

# Assembly evaluation
QUAST was used to evaluate all assemblies ...

# Structural and functional annotation
For annotation of the PacBio assembly Prokka was used

# Synteny comparison


# RNA-seq data preprocessing


# RNA-seq reads alignment


# Post-mapping analyses


# Differential expression analysis


# Plasmid identification
