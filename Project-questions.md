# Questions for higher grades
Paper 1, 2, 4:
DO NOT ANSWER: Q29 in section “to get a 4” and sections “Binning”, “Binning
evaluation” and “Phylogenetic placement”
To get a 4:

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
* Number of contigs - 8, total length 3132201 bp
* Number of bubbles - 1, total length 15016 bp
* unassembled sequences - 29, total length 153815 bp
* N50 - 2,775,133
* L50 - 1

The SPAdes log did not include these stats. 

6. What intermediate steps generate informative output about the assembly?

Answer: For Canu the preprocessing steps generate outputs regarding the corrected reads, trimmed reads and unassembled reads. The ... step include information about ...
The SPAdes preprocessing step include information about read correction, it also include information about the graph generation with k-mere sizes 21, 33 and 55.

7. How many contigs do you expect? How many do you obtain?

Answer: If the genome was assembled perfectly it would produce a copy of the refernce genome which has 7 contigs (1 chromosome and 6 plasmids). The PacBio assembly resulted in 9 contigs (8 according to Canu but QUAST and other softwares treat the bubble as a contig since I did not remove it so that is why I answer 9 here). The Illumina and Nanopore assembly produced 16 contigs (45 scaffolds in total).

8. What are “contigs”, “unitigs” and “scaffolds”?

Answer:
* Contig - A set of DNA sequences which overlap to produce a contiguous sequence of genomic region.
* Unitig - A sequence without branches in assembly graph, thus the assembler is certain of how to assemble this sequence
* Scaffold - A sequence of ordered contigs separted by gaps (marked with N)

9. Do you expect the same result between different assemblers, for the same
data?

Answer: In a perfect scenario that would be the case but since different assemblers use different assembly algorithms and preprocessing steps they will likely not produce identical assemblies even though they use the exact same data.
 
10. What does it mean that coverage of a genome is 98% at depth of 40X?

Answer: 98% coverage means that the reads cover 98% of the reference genome and depth 40X means that the each nucleotide, on average, is present in 40 reads.

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?

Answer: When there ambiguity in regarding nucleotides in the assembly the  is also the IUPAC Ambiguity Codes for Nucleotide Degeneracy which I have summarized in the table below.

| Letter   | Meaning        |
-----------------------------
| R        | A or G         |
| Y        | C or T         |
| B        | not A          |
| D        | not C          |
| K        | G or T         |
| M        | A or C         |
| H        | not G          |
| V        | not T          |
| S        | G or C         |
| W        | A or T         |
| N        | any nucleotide |

**Assembly evaluation**
12. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.

Answer: 

13. How does your assembly compare with the reference assembly? What could
have caused the differences?

Answer: 

14. Do you think your assembly is better/worse than the public one?
Answer: 

**Annotation**
18. What is the difference between structural and functional annotation?

Answer: 

19. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?

Answer: 

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Answer: 

21. How can you evaluate the quality of the obtained functional annotation?

Answer: 

**Homology search**
22. What available variants of Blast+ are out there and what type of
query/database do they use?

Answer: 

23. How relevant is the output format that you choose?

Answer: 

**Mapping**
25. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?

Answer: 

26. What percentage of your reads map back to your contigs? Why do you think
that is?

Answer: 

27. What do you interpret from your read coverage differences across the
genome?

Answer: 

28. Do you see big differences between replicates?

Answer: 

**Read counting**
30. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?

Answer: 

**Expression analyses**
31. If your expression results differ from those in the published article, why could
it be?

Answer: 

32. How do the different samples and replicates cluster together?

Answer: 

33. How did you sort your differential expression results? Why?

Answer: 

34. Do you need a normalization step? What would you normalize against? Does
DESeq do it?

Answer: 

To get a 5:
**Reads quality control**
1. How is the quality of your data?

Answer: 

2. How important is read preprocessing for downstream analyses and why?

Answer: 

3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?

Answer: 

**Reads preprocessing**
4. How many reads have been discarded after trimming?

Answer: 

5. How can this affect your future analyses and results?

Answer: 

6. How is the quality of your data after trimming?

Answer: 

7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

Answer: 

**Genome and Metagenome Assembly**
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?

Answer: 

9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?

Answer: 

**Annotation**
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?

Answer: 

11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?

Answer: 

**Binning evaluation**
12. What is the difference between the estimates of “contamination” and
“heterogeneity”?

Answer: 

13. Is it useful to have a rough ID of your assembled genome? Why?
Homology search

Answer: 

14. What is the e-value and the bitscore? How do they relate to your database’s
size? Do we expect low or high values of e-values and bitscores for the best
blast matches?

Answer: 

**Mapping**
15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?

Answer: 

16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?

Answer: 

**Expression analyses**
17. What effect and implications does the p-value selection have on the
expression results?

Answer: 

18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?

Answer: 

19. What would you do to increase the statistical power of your expression
analysis?

Answer: 