# Questions for higher grades
Paper 1, 2, 4:
__DO NOT ANSWER__: Q29 in section “to get a 4” and sections “Binning”, “Binning
evaluation” and “Phylogenetic placement”

# To get a 4:

**Reads quality control**
1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?

Answer: The file begins with a header (starting with "@") followed by the nucleotide sequence, what then sets this file type apart from common fasta files is the fact that it also has two more fileds. One beginning with "+" and then the quality scores as single ASCII characters corresponding to each sequenced nucleotide.

2. What is read preprocessing?

Answer: Read preprocessing includes both quality control steps as well as sequence trimming. The first step is to perform a quality control of the sequence data, review it to know how to setup the trimming to the trim the data to remove low quality bases and adaptors sequences. The last step is to perform a quality control after trimming to check if the trimming was effective or not.

3. What parameters are of interest when looking into read quality?

Answer: Interesting parameters are:
Phred quality score - provides information of error probability, 20 is often the lowest acceptable score (P=0.01).
A FastQC report includes these categories: 
* Per base sequence quality
* Per tile sequence quality
* Per sequence quality scores
* Per base sequence content
* Per sequence GC content
* Per base N content
* Sequence Length Distribution
* Sequence Duplication Levels
* Overrepresented sequences
* Adapter Content

**Genome and Metagenome Assembly**

4. What does it mean to assemble genomic reads and what should the output
be?

Answer: It means to take preprocessed reads (fastq files) and assembling the reads into contigs using an assembly algorithm. The output file containing the contigs is a fasta file.

5. What information can you get from the plots and reports given by the
assembler (if you get any)?
The Canu report include:
* Number of contigs - 8, total length 3,132,201 bp
* Number of bubbles - 1, total length 15,016 bp
* unassembled sequences - 29, total length 153,815 bp
* N50 - 2,775,133
* L50 - 1

The SPAdes log did not include these stats. 

6. What intermediate steps generate informative output about the assembly?

Answer: For Canu the preprocessing steps generate outputs regarding the corrected reads, trimmed reads and unassembled reads. It also include information about graph construction. The SPAdes preprocessing step include information about read correction, it also include information about the graph generation with k-mere sizes 21, 33 and 55.

7. How many contigs do you expect? How many do you obtain?

Answer: If the genome was assembled perfectly it would produce a copy of the refernce genome which has 7 contigs (1 chromosome and 6 plasmids). The PacBio assembly resulted in 9 contigs (8 according to Canu but QUAST and other softwares treat the bubble as a contig since I did not remove it so that is why I answer 9 here). The Illumina and Nanopore assembly produced 16 contigs (45 scaffolds in total).

8. What are “contigs”, “unitigs” and “scaffolds”?

Answer:
* Contig - A set of DNA sequences which overlap to produce a contiguous sequence of genomic region
* Unitig - A sequence without branches in the assembly graph, thus the assembler is certain of how to assemble this sequence
* Scaffold - A sequence of ordered contigs separted by gaps (marked with N)

9. Do you expect the same result between different assemblers, for the same
data?

Answer: In a perfect scenario that would be the case but since different assemblers use different assembly algorithms and preprocessing steps they will likely not produce identical assemblies even though they use the exact same data.
 
10. What does it mean that coverage of a genome is 98% at depth of 40X?

Answer: 98% coverage means that the reads cover 98% of the reference genome and depth 40X means that the each nucleotide, on average, is present in 40 reads.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?

Answer: When there is ambiguity regarding nucleotides in the assembly the IUPAC Ambiguity Codes for Nucleotide Degeneracy is used, Table 1 below contain the letters and meaning behind them.

Table 1: This table contains the IUPAC Ambiguity Codes for Nucleotide Degeneracy.
| Letter | Meaning        |
|--------|----------------|
| R      | A or G         |
| Y      | C or T         |
| B      | not A          |
| D      | not C          |
| K      | G or T         |
| M      | A or C         |
| H      | not G          |
| V      | not T          |
| S      | G or C         |
| W      | A or T         |
| N      | any nucleotide |


**Assembly evaluation**

12. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.

Answer:
* Total assembly size - The size of the assembly provides important information since we often have a reasonable size estimate (reference genome of the species or of close relative) of the genome we are assembling. If this were to diverge from that estimate by a large amount we would know that something has gone wrong (e.g. low quality reads or too few reads) in the assembly process
* Number of contigs - If we have a reference genome we ideally want to have one contig per chromosome/plasmid, that is often not the case but if the number if significantly higher than the number of chromosomes and plasmids then we know that we have a fragmented assembly
* Size of largest contig - This measure is useful to evaluate the quality of the assembly since shows the maximum continuity of the assembly. 
* L50 - Lowest number of contigs that cover half of the total length of the assembly, a lower number is is better since it indicates a more contiguous assembly.


13. How does your assembly compare with the reference assembly? What could
have caused the differences?

Answer: Both assemblies have a larger number of contigs than the reference assembly. This was not surprising since the article used a far more elaborate methods to produce this assembly. They also have a smaller total length than the reference.

14. Do you think your assembly is better/worse than the public one?

Answer: I think that both of my assemblies are worse than the refernece since the assembly methods were simpler. Had I polished the PacBio assembly using Illumina reads and then used the Illumina and Nanopore assembly for gap-closing I might have gotten a similar result.

**Annotation**

18. What is the difference between structural and functional annotation?

Answer: Structural annotation is identifies genomic elements such as genes and regulatory elements which the functional annotation then aims to determine the function of each structural element.

19. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?

Answer: It detects coding DNA sequences (CDSs), tRNAs rRNAs and tmRNA. My general answer is that I would trust features more if they are highly conserved in the genome such as the RNAs. CDSs labeled as "hypothetical protein", which are proteins that without known function, are the ones I you trust the least since there is nothing to compare them against.

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Answer: It is more difficult since eukaryotic genomes are much more complex compared to prokaryotic genomes. E.g. introns which means that it is not as simple as identifying the beginning and end of a gene and then look at homologous sequence to search for its function. Instead the gene sequence has to be examined for splice sites to identify introns which can then be excluded. It is also possible that the gene can be spliced in different ways to produce different proteins which also add complexity. This was just one example but it clearly shows the increasing difficult of annotating eukaryotic genomes.

21. How can you evaluate the quality of the obtained functional annotation?

Answer: I compared the annotation to the reference genome (as can be seen in my notebook), the results were not exactly the same but I deemed them similar enough to proceed with it. 

**Homology search**

22. What available variants of Blast+ are out there and what type of
query/database do they use?

Answer: The most common variants are BLASTn and BLASTp which are used for comparing nucleotide sequences to nucleotide sequences and proteins to proteins respectively. BLASTx translates nucleotide sequences into amino acid sequences in order to compare them to proteins while tBLASTn does the opposite, translates proteins into nucleotide sequences and compare them to nucleotide sequences. Lastly, tBLASTx translates both the nucleotide query sequence and the nucleotide sequences in the database to amino acid sequences and then compares them. Table 2 Contains a summary of the BLAST variants.

Table 2: Table showing BLAST variants with their corresponding query and database types.
| BLAST variant | Query type   | Database type |
|---------------|--------------|---------------|
| BLASTn        | Nucleotide   | Nucleotide    |
| BLASTp        | Protein      | Protein       |
| BLASTx        | Nucleotide   | Protein       |
| tBLASTn       | Protein      | Nucleotide    |
| tBLASTx       | Nucleotide   | Nucleotide    |


23. How relevant is the output format that you choose?

Answer: The choice of output format is crucial for how the data is going to be used. In my analysis I used BLASTn with a the tabular output format to get a compatible file with ACT. If I would have liked to review the file my self I would have chosen the output format to be a txt file, it all depends on the intended use case.  

**Mapping**

25. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?

Answer: Sequence Alignment Map (SAM) is a text based file format which contains a header and a sequence alignment section. SAM files are not space efficient since they are text based and are therefor often converted to Binary Alignment Map (BAM) files instead, which as the name suggest compresses the text to a binary representation. Thus, SAM files should be compressed to BAM files in order to make the files more manageable. 

26. What percentage of your reads map back to your contigs? Why do you think
that is?

Answer: As can be seen from the results is my notebook (Table 5 and 6) the percentage of mapped reads are above 98% for all samples which is good. My theory for why not all reads could be mapped are that some genes might have been fragmented in or are missing from the assembly, there could also be some contamination in the RNA-seq reads which would affect this metric.

27. What do you interpret from your read coverage differences across the
genome?

Answer: As can be seen in Figure 1 the read coverage depth varies across the genome which seems reasonable since gene expression varies. There is coverage depth across almost all bins (1000 bp) of the genome, since we are dealing with a bacterial genome we expect most of it to be expressed to some extent since prokaryotic genomes are mostly composed of coding sequences unlike eukaryotic genomes.

Figure 1: Shows the average coverage depth for each bin in all six replicates (serum: ERR1797969, ERR1797970 and ERR1797971; BH: ERR1797972, ERR1797973 and ERR1797974). 
![image](https://github.com/user-attachments/assets/bc1ed36d-c979-4357-a7de-764e584576ce)


28. Do you see big differences between replicates?

Answer: Comparing the replicates (see Figures 1-3) we see that there are only minor differences among the different replicates for each sample. This can be clearly seen from the scatter plots with correlations coefficients in Figure 2 and the density functions in Figure 3.


Figure 2: Pairplot showing all six replicates compared to each other with the dots in the scatterplots representing average coverage depth for a bin. It also shows the density function for each replicate on the main diagonal (not scaled as in Figure 3)
![image](https://github.com/user-attachments/assets/db29ead5-aa54-4a7e-8421-742113c1b716)


Figure 3: Shows the scaled coverage depth density function for each replicate.
![image](https://github.com/user-attachments/assets/8c0973c8-8b12-4a3d-8c29-8a7cf381e3a7)

**Read counting**

30. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?

Answer: Of 3119 genes, 2795 are expressed (replicate count >= 10 for at least three replicates) which is 90% of all genes, a histogram of the distribution can be found in Figure 4. The limit of replicate count >= 10 for at least 3 replicates was chosen to remove noise from the analysis.

Figure 4: Histogram showing read count per gene after removing genes with a replicate count >= 10 for at least three replicates.
![histogram_gene_counts_final](https://github.com/user-attachments/assets/6eeade44-387c-4b35-9b51-ed0859509aa4)

**Expression analyses**

31. If your expression results differ from those in the published article, why could
it be?

Answer: This question has been answered in my notebook, see section [Differential expression analysis](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#differential-expression-analysis).

32. How do the different samples and replicates cluster together?

Answer: The clustering can be viewed in Figures 4 in section [Differential expression analysis](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#differential-expression-analysis) of my notebook. When looking at a hierarchical clustering with two clusters we see that the samples are separated into different clusters. This was not surprising since the PCA plot in Figure 2 (same section), shows a large separation between the clusters in the first principal component (99% variance).

33. How did you sort your differential expression results? Why?

Answer: I sorted my differential expression results on fold change and then chose to highlight the 10 most up/down regulated genes in Table 7 and Figure 4 and a smaller selection for the volcano plot in Figure 3 in section [Differential expression analysis](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#differential-expression-analysis). I chose to sort on fold change since this is the metric I am most interested since my goal was to identify differentially expressed genes.

34. Do you need a normalization step? What would you normalize against? Does
DESeq do it?

Answer: It is necessary to include a normalization step when performing a differential expression analysis since different replicates can differ in library size and coverage depth, the method used by DESeq2 is called median of ratios. The steps are:
* Calculating the geometric mean of each gene across all replicates
* Calculating the ratio of its gene counts to the geometric means for each replicate
* Determining the replicate's size factor as the median of these ratios
* Normalizing each gene count in the replicate by dividing with the size factor

# To get a 5:
**Reads quality control**

1. How is the quality of your data?

Answer: The quality of my data has been discussed in sections [DNA-seq data preprocessing](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#dna-seq-data-preprocessing) and [RNA-seq data preprocessing](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#rna-seq-data-preprocessing) of my notebook.

2. How important is read preprocessing for downstream analyses and why?

Answer: Read preprocessingIt is essential for downstream analyses. Without it we would not know anything about the quality of the data which or if it needs to be trimmed in order to remove adaptors and low quality bases/sequences. If we proceed with low quality data we will not be able to produce any trustworthy results in any downstream analysis steps. Thus, it is crucial to preprocess data before proceeding with using it. 

3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?

Answer: As mentioned in my notebook section in [RNA-seq data preprocessing](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#rna-seq-data-preprocessing), the RNA-seq data generated some fails regarding the Sequence Duplication Levels and Overrepresented sequences. This is likely just the result of sequencing RNA, since genes are expressed multiple times we expect multiple copies of the same RNA molecules. Thus, I would not consider these "failed" tests to have a substantial negative effect on downstream analysis steps.

**Reads preprocessing**

4. How many reads have been discarded after trimming?

Answer: The number of reads for each sample for both DNA-seq data and RNA-seq data can be found in Tables 3 and 4 respectively.

Table 3: Number of reads before and after trimming for the DNA-seq data
| Sample                        | Read count before trimming | Read count before trimming (paired) | Read count after trimming (unpaired) |
|-------------------------------|----------------------------|-------------------------------------|--------------------------------------|
| E745-1.L500_SZAXPI015146-56_1 | 1,666,667                    | 1,523,347                             | 137,329                               |
| E745-1.L500_SZAXPI015146-56_2 | 1,666,667                    | 1,523,347                             | 1,427                                 |


Table 4: Number of reads before and after trimming for the RNA-seq data
| Replicate         | Read count before trimming | Read count after trimming (paired) | Read count after trimming (unpaired) |
|-------------------|----------------------------|------------------------------------|--------------------------------------|
| ERR1797969_pass_1 | 13,070,563                   | 12,785,407                           | 175,892                               |
| ERR1797969_pass_2 | 13,070,563                   | 12,785,407                           | 90,165                                |
| ERR1797970_pass_1 | 14,692,749                   | 14,372,991                           | 199,949                               |
| ERR1797970_pass_2 | 14,692,749                   | 14,372,991                           | 98,350                                |
| ERR1797971_pass_1 | 14,038,660                   | 13,728,546                           | 196,447                               |
| ERR1797971_pass_2 | 14,038,660                   | 13,728,546                           | 92,403                                |
| ERR1797972_pass_1 | 13,756,876                   | 13,435,065                           | 212,459                               |
| ERR1797972_pass_2 | 13,756,876                   | 13,435,065                           | 87,884                                |
| ERR1797973_pass_1 | 13,697,654                   | 13,387,421                           | 202,237                               |
| ERR1797973_pass_2 | 13,697,654                   | 13,387,421                           | 87,153                                |
| ERR1797974_pass_1 | 12,413,971                   | 12,113,067                           | 204,852                               |
| ERR1797974_pass_2 | 12,413,971                   | 12,113,067                           | 76,312                                |

5. How can this affect your future analyses and results?

Answer: The lower number of reads can have a negative effect since there are less sequences to assemble which lead to reduced coverage depth and could also reduce the total coverage.

6. How is the quality of your data after trimming?

Answer: As discussed in sections [DNA-seq data preprocessing](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#dna-seq-data-preprocessing) and [RNA-seq data preprocessing](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#rna-seq-data-preprocessing) of my notebook, the quality for both the DNA-seq and RNA-seq data did not improve in a significant manner. Hence, I chose to use the un-trimmed reads in both cases for the downstream analysis steps. 

7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

Answer: The thresholds I chose were:
* Leading: 3 - removes any leading bases below a Phred score of 3, used to remove low quality bases from the beginning of the sequence
* Trailing: 3 - removes any trailing bases below a Phred score of 3, used to remove low quality bases from the end of the sequence
* Slidingwindow: 4:20 - scans the sequence using a window size of 4 and cuts the sequence when the average quality of the sequence drops below 
a Phred score of 20
* Minimum length: 36 - removes any sequence with a length below 36 bp

I chose these parameters to remove low quality bases and short sequences which could cause issues during the assembly. At the same time the quality seemed reasonably good before trimming for all sequences (DNA and RNA) so I did not want the trimming to be too aggressive which could remove a high number of sequences which in turn could cause problems during the assembly.

**Genome and Metagenome Assembly**

8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?

Answer: k-mers are the substrings of a sequence of length k which are used assemblers to find overlaps. The choice of k varies like we could see previously SPAdes used k-mers of sizes 21, 33 and 55 and the merged the results to produce the final assembly. Choosing a small value of k increases the chance of finding overlapping sequences and is often used with short-read data. The negative side of short k-mers is that the can easily create overlaps by random chance, especially with repetitive sequences, which more complex graphs that complicates the assembly process. Large k-mers are therefor better at resolving repeats and create simpler graphs which are more easily assembled. They are more sensitive to sequencing errors since longer sequences have to overlap and require hinger coverage in order to ensure longer overlaps.

9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?

Answer: The idea behind read correction is to identify errors in the reads and correct them before proceeding with the analysis. In my analysis Canu performed this as the first step of the assembly process, Canu uses overlapping reads to correct for sequencing errors.

**Annotation**

10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?

Answer: This is discussed in my notebook section [Structural and functional annotation](https://github.com/linusedman/genomeAnalysis/wiki/Notebook#structural-and-functional-annotation), the feature counts from my analysis can be found in Table 3 and the feature count for the reference genome can be found in Table 4 (same notebook section).

11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?

Answer: The number of CDSs labeled as hypothetical proteins are 1,368 out of 3,119 CDSs which could indicate the presence of novel proteins or could be caused by fragmentations in the assembly which prevented Prokka from finding homologues sequences to the CDSs. The reference genome contains 884 hypothetical proteins so it is likely that there is a large amount of novel proteins in the genome or proteins that require other  annotation tools (e.g. eggNOG-mapper which is based on orthology) since Zhang _et al._ (2017) also used Prokka for annotation of the reference assembly. 

**Mapping**

15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?

Answer: Factors that can cause mRNA reads to not map to genes in the chromosome could be because of misassembled genes, degradation or contamination as well as sequencing errors in the RNA-seq data. When dealing with eukaryotes there is also the issue of splicing which removed introns from the sequence which means that the mRNA is no longer a perfect match of the gene it self. Hence, the process of mapping mRNAs to their corresponding genes is far more difficult in eukaryotes than prokaryotes.

16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?

Answer: This depends on whether we are dealing with DNA-seq data or RNA-seq data. If its DNA-seq data then there is only natural that there are reads that map to sequences that are not genes since all of the DNA is not composed of genes (regulatory sequences, UTRs, transposons  etc.). For RNA-seq data the structural annotation might be incomplete with some genes missing that are present in the RNA-seq data or the data has been contaminated which could also be the case for the DNA-seq data.

**Expression analyses**

17. What effect and implications does the p-value selection have on the
expression results?

Answer: By choosing a higher p-value as the threshold we decrease the chance of false positive results but at the same time some true positive results might be discarded. Thus, the choice of p-value threshold is a tradeoff between specificity and sensitivity.

18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?

Answer: p-value is the probability of observing a result by random chance which the q-value is the false discovery rate (FDR) adjusted p-value. It is the probability of a significant result being a false positive considering multiple test while p-value only considers one. The q-value is the one I used to determine the significance of the results since it is designed to handle the multiple test while balancing specificity and sensitivity better than the standard p-value is.

19. What would you do to increase the statistical power of your expression
analysis?

Answer: The methods I applied to increase the statistical power of my expression analysis was to normalize the gene counts and filer out low count genes before the analysis. If the it was possible I would have liked to have access to more replicates per sample to further increase the statistical power.