Your project plan should address at least the following points:
* What is the aim of your project? What question(s) do you want to answer with your research?
* What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?
* What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyse the data?
* What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)
* How will you organize your data? (see “Project Organization”)

# Overview of the project
## Goals
    j

## Samples and datatypes

# Analyses roadmap

# Time frame
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f20a6115-7fff-d38e-ae93-41621e7ab0c1"><div dir="ltr" style="margin-left:-69.75pt;" align="left">
Day | Time | Process | Status | Data type | Software | Estimated time
-- | -- | -- | -- | -- | -- | --
28/3 | 2 h | Intro seminar | Completed | - | - | 2 h
1/4 | 1.5 h | Github workshop | Completed | - | GitHub | 4 h
1/4-3/4 |   | Project planning | In progress | - | GitHub | 10 h
7/4 |   | Assembly | Incompleted | PacBio (FASTQ) | Canu | ~ 4.5 h (1 core)
7/4-10/4 |   | Reads quality control | Incompleted | Illumina (FASTQ), Nanopore (FASTQ) | FastQC | ~ 10 min / file
7/4-10/4 |   | Reads preprocessing | Incompleted | Illumina (FASTQ) | Trimmomatic | ~ 50 min / file
7/4-10/4 |   | Reads quality control post-trimming | Incompleted | Illumina (FASTQ) | FastQC | ~ 10 min / file
10/4 |   | Second assembly | Incompleted | Illumina (FASTQ), Nanopore (FASTQ) | Spades | ~ 2 h (1 core)
14/4-21/4 |   | Answer higher grade questions | Incompleted | - | GitHub | 8 h
14/4 |   | Assembly evaluation | Incompleted | Both assemblies (FASTA) | QUAST | < 15 min (1 core) / file
22/4 |   | Structural and functional annotation | Incomplete | Both assemblies (FASTA) | Prokka | < 5 min (1 core) / file
25/4 |   | Synteny comparison | Incompleted | Both assemblies (FASTA), E. faecium genome (FASTA) | MUMmerplotACT | < 5 min (1 core)?
25/4 |   | Reads quality control | Incompleted | Illumina RNA-seq (FASTQ) | FastQC | ~ 10 min / file
25/4 |   | Reads preprocessing | Incompleted | Illumina paired-end reads (FASTQ) | Trimmomatic | ~ 50 min / file
25/4 |   | Reads quality control post-trimming | Incompleted | Illumina paired-end reads (FASTQ) | FastQC | ~ 10 min / file
28/4 |   | Alignment | Incompleted | Illumina paired-end reads (FASTQ), Final assembly (FASTA) | BWA | ~ 30 min (1 core)
2/5 |   | Differential expression - read counting | Incompleted | Illumina paired-end reads (FASTQ), Alignment (BAM) | Htseq | ~ 2-7 h (1 core)
9/5 |   | Differential expression - gene identification | Incompleted | Read counts(CSV) | DESeq2 | ?
14/5 |   | Plasmid Identification - database comparison | Incompleted | Final assembly (FASTA) | BLASTn | ?
15/5 |   | Plasmid Identification - visualization | Incompleted | Final assembly (FASTA) | IGVMUMmerplot | ??
15/5-23/5 |   | Finalising Wiki | Incompleted | - | GitHub | 8 h
15/5-27/5 |   | Project presentation - making presentation | Incompleted | - | PowerPoint | 8 h
28/5 |   | Project presentation - presentation | Incompleted | - | - | 10 + 5 min

</div></b>

# Data management plan
