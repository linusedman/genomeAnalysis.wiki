# 28/3
* Attended the introduction seminar

# 1/4
* Created Github repo
* Setup file organisation structure
* Started working on the project plan

# 2/4
* Continued working with the project plan
* Roadmapped the analyses steps with corresponding softwares

# 3/4
* Attended the first computer lab
* Revised the analyses roadmap
* Completed the time frame

# 7/4
* Revised the project plan according to feedback
* PacBio assembly completed using Canu
* Illumina data has been preprocessed using Trimmomatic


# 9/4
* Debugged the script for short- and long-read assembly using spades
* Assembled trimmed Illumina short- and Nanopore long reads using Spades

# 10/4
* Assembled Illumina short-reads without trimming and Nanopore long-reads
* Ran Quast on all three assemblies 
* Concluded that the PacBio assembly was the best
* Ran Prokka on the PacBio assembly
* Made a new PacBio assembly and adjusted the expected genome size to 3.1m

# 25/4
* Ran Quast on the new PacBio assembly
* Evaluated the new PacBio assembly - chose to proceed with the new one
* Ran Prokka on the new assembly
* Collected reference genome
* Mapped assembly to reference genome using nucmer
* Ran FastQC on RNA pair-end trimmed RNA sequences

# 2/5
* Ran blast to create a comparison file compatible with ACT (.tab)
* Collected metadata on RNA-seq data
* Evaluated RNA-seq QC reports and chose to proceed with them
* Started BWA alignment against the assembly for both BH and serum samples along with file indexing and conversion to BAM-files using samtools
* Completed scripts for read counting with htseq

# 9/5
* Ran HTSeq for both BH and serum
* Created PCA- and volcano plots for the differential expression analysis
* Ran BUSCO and got good results for PacBio assembly
* Copied project questions and started answering them

# 14/5
* Running BUSCO for Illumina/Nanopore assembly
* Finalizing differential expression analysis

# 15/5
* Differential expression analysis complete
* Revised scripts to correct paths