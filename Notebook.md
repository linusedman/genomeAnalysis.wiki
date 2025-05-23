# DNA-seq data preprocessing
## Short-reads
The Illumina short-read data files were quality controlled using FastQC. From the reports it was clear that the files had already been preprocessed since there was no sign of any adapters and the quality seemed good. The reads were then preprocessed using Trimmomatic (without adaptor clipping), the difference in quality was not substantial but was improved, although the read lengths were reduced for some reads and there were fewer reads over all.

## Long-reads
Neither the PacBio reads nor the Nanopore reads had to be preprocessed before assembly. 

# Genome assembly
## Long-read assembly
Using Canu the PacBio reads were assembled, after reviewing Zhang et al. (2017) I chose an expected genome size of 3.1m.

## Short- and long-read assembly
Using SPAdes the Illumina short-reads and Nanopore long-reads were assembled using the original data.

# Assembly evaluation

## QUAST
### PacBio assembly
The PacBio assembly produced 9 contigs, the total length was 3,147,217 bp and the size of the largest contig was 2,775,133 bp. Compared to Zhang et al. (2017) where they identified one chromosome and 6 plasmids (7 contigs), the size of the chromosome was 2,765,010 bp and the genome size including all 6 plasmids was determined to be 3,168,410 bp. There are some differences as can be expected since this assembly only used PacBio reads with Canu while Zhang et al. (2017) used PacBio reads with Celera assembler and then corrected with BWA by aligning Illumina reads. In order to close remaining gaps Zhang et al. (2017) used both gap spanning PCR and also assembled Illumina and Nanopore reads using SPAdes. Considering this vastly more complex method I consider the results produced by Canu to be resonable, since the chromosome has is contained within a single contig (although to perfectly assembled) and the total size of the assembly is similar to the genome size.

### Short- and long-read assembly
The Illunima and Nanopore assembly produced 16 contigs (45 scaffolds in total), the total length was 3,134,737 bp and the size of the largest contig was 840,748 bp. That this assembly would produce a far less similar result to the final assembly from Zhang et al. (2017) and the PacBio assembly was expected since Zhang et al. (2017) only used this type of assembly for gap closing of two contigs.

## BUSCO
I used BUSCO to evaluate the completeness of the two assemblies. The assemblies were compared to the lineage set _lactobacillales_odb10_ in order to get a meaningful completeness score since _Enterococcus faecium_ belongs to the order _Lactobacillales_. The results can be found in Tables 1 and 2 below.

Table 1: BUSCO results for the PacBio assembly.
| Category                         | Count | Percentage |
|----------------------------------|-------|------------|
| Complete BUSCOs                  | 398   | 99.0%      |
| - Complete single-sopy           | 394   | 98.0%      |
| - Complete duplicated            | 4     | 1.0%       |
| Fragmented BUSCOs                | 3     | 0.7%       |
| Missing BUSCOs                   | 1     | 0.3%       |
| Total BUSCO groups searched      | 402   | 100%       |


Table 2: BUSCO results for the Illunima and Nanopore assembly
| Category                         | Count | Percentage |
|----------------------------------|-------|------------|
| Complete BUSCOs                  | 400   | 99.5%      |
| - Complete single-copy           | 396   | 98.5%      |
| - Complete duplicated            | 4     | 1.0%       |
| Fragmented BUSCOs                | 1     | 0.2%       |
| Missing BUSCOs                   | 1     | 0.3%       |
| Total BUSCO groups searched      | 402   | 100%       |

From the BUSCO results shown in Tables 1 and 2 there appears only one difference between the two assemblies, namely that there are two BUSCO genes that are fragmented in the PacBio assembly that are complete and single-copy in the Illunima and Nanopore assembly. This small difference could indicate that the Illumina and Nanopore assembly is more complete and cleaner, although this BUSCO run only considers 402 genes which might not be representative of all genes in the _Enterococcus faecium_ E745 genome. Otherwise, the results for both assemblies look promising with there only being one missing gene for both assemblies. The missing gene was _YggT_ which is not present in the _Enterococcus faecium_ E745 reference genome, the reference genome used for this study was [GCA_001750885.1](https://www.ebi.ac.uk/ena/browser/view/GCA_001750885.1) which is the one produced in Zhang et al. (2017).

## Conclusion
Since the BUSCO results were similar for both assemblies I chose to proceed with the PacBio assembly since it produced fewer and larger contigs with one covering the entire chromosome.

# Structural and functional annotation
For annotation of the PacBio assembly Prokka was used, results from the output txt file is shown in Table 3 below and the corresponding stats for the reference genome can be found in Table 4.

Table 3: Prokka txt output stats.
| Feature         | Count         |
|-----------------|---------------|
| CDS             | 3,119         |
| rRNA            | 20            |
| tRNA            | 85            |
| tmRNA           | 1             |

Table 4: Stats from reference genome.
| Feature         | Count         |
|-----------------|---------------|
| CDS             | 3,093         |
| rRNA            | 18            |
| tRNA            | 70            |
| tmRNA           | 1             |

The results shown in Tables 3 and 4 show that the annotation performed by Prokka was successful and produced similar stats to the reference genome. There are some differences, most notably the number of tRNAs, which could be caused by fragmented genes or non-functional ORFs causing Prokka to predict more coding DNA sequences.

# Synteny comparison
The synteny comparison was performed Artemis Comparison Tool (ACT) but in order to use this software I first had to produce a comparison file in a compatible format. This was done using BLASTn with the PacBio assembly and the reference genome. The files used for synteny comparison in ACT were _comparison.tab_ (comparison file), _GCA_001750885.1.embl_ (reference genome) and _pacbio.gff_ (annotated assembly from Prokka), the results can e viewed below in Figure 1.

![act](https://github.com/user-attachments/assets/cd87ac18-8aba-4e44-b475-3a0d827ed79b)
Figure 1: Output from ACT comparison of the reference genome and annotated PacBio assembly. Red lines are forward strand matches and blue lines are reverse strand matches. Only the first contig is used in ACT.

From the results shown in Figure 1 it is clear that there is a good match between the sequences with the entire chromosome (first contig) being aligned collinearly to the reference. Notable here is the fact that my assembly does not share the staring point with the reference, this is the reason why the first sequence of my assembly matches the end of the reference, since it is a circular chromosome this difference is to be expected because the assembly can begin at any position along the chromosome. Thus, the synteny is strong which was to be expected if the assembler was successful in creating a assembly of reasonably high quality.

# RNA-seq data preprocessing
Similaly to the Illumina DNA reads the Illumina RNA reads were first quality controlled using FastQC then trimmed and quality controlled once more after trimming. The quality before trimming was over all good with sequences in the range 50-100 bp, although there were some potetial problematic stats highlithed in the report. Namely the Sequence Duplication Levels and Overrepresented sequences, which would be indicative of issues (e.g. PCR amplification bias and adaptor contamination) if these were DNA-seq results. In this case we are evaluating RNA-seq data so this is likely the result of some genes being highly expressed, rRNA contamination and some adaptor remaining (which is shown in the report to be the case). After trimming the quality of the reads was not notably improved and the only major difference was a reduced number of sequences and shorter sequences. Thus, I chose to proceed with the original data since it was comprised of more and longer sequences.

# RNA-seq reads alignment & Post-mapping analyses
The alignment of the RNA-seq reads to the assembly was done using BWA and then to convert the SAM files to BAM files, sort and index them, I used SAMtools. This was done for each replicate for both BHI and serum samples. The results of the mapping can be viewed in Table 5 and a summary can be found in Table 6, SAMtools flagstat was used to view the results from the BAM files.

Table 5: The results of the RNA-seq mapping to the PacBio assembly for each replicate. Serum: ERR1797969, ERR1797970 & ERR1797971. BHI: ERR1797972, ERR1797973 & ERR1797974.
| Replicate      | Total Reads | Primary Alignments | Secondary Alignments | Supplementary Alignments | Duplicates | Primary Duplicates | Mapped Reads | Primary Mapped Reads | Paired Reads | Read1     | Read2     | Properly Paired | Both Mates Mapped | Singletons | Mate Mapped to Different Chr | Mate to Different Chr (MAPQ ≥ 5) |
|----------------|-------------|---------------------|------------------------|---------------------------|------------|---------------------|---------------|-----------------------|---------------|------------|------------|------------------|----------------------|-------------|------------------------------|------------------------------|
| ERR1797969     | 26172327    | 26141126            | 0                      | 31201                     | 0          | 0                   | 25715181      | 25683980              | 26141126      | 13070563   | 13070563   | 25110412         | 25682296              | 1684        | 5534                         | 2364                         |
| ERR1797970     | 29422990    | 29385498            | 0                      | 37492                     | 0          | 0                   | 28938873      | 28901381              | 29385498      | 14692749   | 14692749   | 28274388         | 28899340              | 2041        | 7094                         | 3430                         |
| ERR1797971     | 28112012    | 28077320            | 0                      | 34692                     | 0          | 0                   | 27633023      | 27598331              | 28077320      | 14038660   | 14038660   | 27060704         | 27596506              | 1825        | 6006                         | 2962                         |
| ERR1797972     | 27538352    | 27513752            | 0                      | 24600                     | 0          | 0                   | 27149178      | 27124578              | 27513752      | 13756876   | 13756876   | 26619908         | 27123444              | 1134        | 2416                         | 1241                         |
| ERR1797973     | 27418669    | 27395308            | 0                      | 23361                     | 0          | 0                   | 27048913      | 27025552              | 27395308      | 13697654   | 13697654   | 26524664         | 27024298              | 1254        | 2480                         | 1328                         |
| ERR1797974     | 24849671    | 24827942            | 0                      | 21729                     | 0          | 0                   | 24510715      | 24488986              | 24827942      | 12413971   | 12413971   | 24038102         | 24487890              | 1096        | 2116                         | 1051                         |

Table 6: Summary table of the results for BHI and serum samples.
| Metric                       | Serum (avg)    | BHI (avg)      |
|------------------------------|----------------|----------------|
| Mapping rate                 | 98.3%          | 98.6%          |
| Properly paired              | 96.2%          | 96.8%          |
| Supplementary alignments     | 34,462         | 23,230         |
| Singletons                   | 1,850          | 1,161          |
| Inter-chromosomal mates      | 6,211          | 2,337          |
| Duplicates                   | 0              | 0              |

From the results in Tables 5 and 6 we can observe that all samples show a high read mapping level (>98%) which indicates that the quality of the RNA-seq data was high and preprocessed properly, as well as the fact that the PacBio assembly was highly accurate. All samples also show a high rate of properly paired reads (>96%) which further supports the high quality level of RNA-seq data. However, regarding the levels of supplementary aligned reads, singletons and reads with inter-chromosomal mates we can observe a difference between serum and BHI samples. This could result from challenges with library preparations of the serum samples. Over all the levels are quite low and the reads with inter-chromosomal mates is likely caused, at least to some extent, by inaccuracies in the assembly. The number of duplicates is 0 for all samples which is the case since I did not specify the script to count duplicates. In conclusion, the read mapping was successful, of high quality and thus, suitable for use in the differential expression analysis.

# Differential expression analysis
The first step of the differential expression analysis was read counting, this was done using HTSeq. After this was done the count files were downloaded from UPPMAX to my own computer on which I used the R libary DESeq2 to perform the differential expression analysis. This analysis produced several plots, a PCA plot, showing the different samples in the first two principal components, is found in Figure 2, a volcano plot highlighting the five most up/down regulated genes is found in Figure 3 and a heatmap showing the ten most up/down regulated genes can be found in Figure 4.

![pca_plot_final](https://github.com/user-attachments/assets/2a3b2909-4e7b-4c55-a2d1-aab9f7e02940)

Figure 2: This figure shows a PCA plot of the gene expression of the different samples of the two most prominent principal components. The first principal component comprises 99% of the variance, meaning it dominates and by itself determines the clustering of the samples which can be seen in Figure 4. The count data was transformed using Variance Stabilizing Transformation (VST) to enhance the visualization. 

From the results shown in Figure 2 it is clear that the samples for each condition cluster together since we only take the first principal component into consideration because of its 99% contribution to the variance. This shows us that there is a substantial difference between the gene expression of the two different conditions. 

![volcano_plot_final](https://github.com/user-attachments/assets/ef6d19c9-fd05-4dd9-99fc-5e2a747b1023)

Figure 3: This is a volcano plot of the differential expression between serum and BHI with the fold change in log2 scale on the x-axis and the adjusted p-value (q-value) in -log10 scale on the y-axis and the 5 most up/down regulated genes labeled with gene names.

![heatmap_top20_log2FC_genes_final](https://github.com/user-attachments/assets/e7284a96-20b4-41d0-9486-5031b308d655)

Figure 4: Heatmap showing the 10 most up/down regulated genes for each sample with the color representing Z-score. The count data was transformed using VST to enhance the visualization before calculating the Z-scores. 

Z-score formula:

$$
Z = \frac{X - \mu}{\sigma}
$$

Where:

* $$\ X \$$ = transformed gene count in the replicate
* $$\ \mu \$$ = mean transformed gene count across all replicates  
* $$\ \sigma \$$ = standard deviation of transformed gene count across all replicates  


From the volcano plot in Figure 3 and the heatmap in Figure 4 we can observe that there is a large difference between the the serum and BHI samples regarding gene expression. The genes identified here are similar to the ones identified in Zhang et al. (2017), the results from my analysis is summarized in Table 7 and a summary of the results form Zhang et al. (2017) can be found in Table 8.

Table 7: 10 most up/down regulated genes in serum compared to BHI in this analysis
| Gene name | Fold change | Product                                                             |
|-----------|-------------|---------------------------------------------------------------------|
| purS      | 657.275200  | Phosphoribosylformylglycinamidine synthase subunit PurS             |
| purQ      | 555.861618  | Phosphoribosylformylglycinamidine synthase subunit PurQ             |
| purC      | 501.711125  | Phosphoribosylaminoimidazole-succinocarboxamide synthase            |
| purL      | 474.191944  | Phosphoribosylformylglycinamidine synthase subunit PurL             |
| purF      | 440.158929  | Amidophosphoribosyltransferase                                      |
| purM      | 336.436242  | Phosphoribosylformylglycinamidine cyclo-ligase                      |
| purH      | 316.548827  | Bifunctional purine biosynthesis protein PurH                       |
| purD      | 307.897126  | Phosphoribosylamine--glycine ligase                                 |
| purN      | 271.014101  | Phosphoribosylglycinamide formyltransferase                         |
| -         | 215.059314  | hypothetical protein                                                |
| accB      | 0.026832    | Biotin carboxyl carrier protein of acetyl-CoA carboxylase           |
| fabF      | 0.026501    | 3-oxoacyl-[acyl-carrier-protein] synthase 2                         |
| fabZ_1    | 0.024640    | 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ               |
| glcR      | 0.023639    | HTH-type transcriptional repressor GlcR                             |
| lacS      | 0.023506    | Lactose permease                                                    |
| fabG_1    | 0.022358    | 3-oxoacyl-[acyl-carrier-protein] reductase FabG                     |
| fruA_5    | 0.022259    | PTS system fructose-specific EIIABC component                       |
| fabD      | 0.020160    | Malonyl CoA-acyl carrier protein transacylase                       |
| acpA      | 0.019322    | Acyl carrier protein                                                |
| lacC_1    | 0.015433    | Tagatose-6-phosphate kinase                                         |


Table 8: 10 most up/down regulated genes in serum compared to BHI from Zhang et al. (2017) (with two predicted RNAs removed)
| Gene name | Fold change | Product                                                    |
|-----------|-------------|------------------------------------------------------------|
| purL      | 422.56      | Phosphoribosylformylglycinamidine synthase 2               |
| purM      | 322.70      | Phosphoribosylformylglycinamidine cyclo-ligase             |
| purH      | 287.82      | Bifunctional purine biosynthesis protein PurH              |
| purD      | 266.60      | Phosphoribosylamine--glycine ligase                        |
| purN      | 260.33      | Phosphoribosylglycinamide formyltransferase                |
| -         | 202.95      | hypothetical protein                                       |
| gspA_2    | 197.50      | General stress protein A                                   |
| gspA_1    | 196.00      | General stress protein A                                   |
| corA_2    | 175.33      | Magnesium transport protein CorA                           |
| chbC      | 173.50      | N,N'-diacetylchitobiose permease IIC component             |
| cfiB_2    | 0.02        | 2-oxoglutarate carboxylase small subunit                   |
| fabZ_2    | 0.02        | 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ      |
| fabF      | 0.02        | 3-oxoacyl-[acyl-carrier-protein] synthase 2                |
| bglF_4    | 0.02        | PTS system beta-glucoside-specific EIIBCA component        |
| fabG_4    | 0.02        | 3-oxoacyl-[acyl-carrier-protein] reductase FabG            |
| glcR_2    | 0.02        | HTH-type transcriptional repressor GlcR                    |
| fruA_4    | 0.02        | PTS system fructose-specific EIIABC component              |
| fabD      | 0.02        | Malonyl CoA-acyl carrier protein transacylase              |
| acpA_1    | 0.02        | Acyl carrier protein                                       |
| lacC_1    | 0.01        | Tagatose-6-phosphate kinase                                |

The results in Tables 7 and 8 show that the results differ from each other which was expected since the assemblies are not the same and the preprocessing of the RNA-seq data was different. This in turn causes differences in the mapping of the RNA-seq data which then affects the differential expression analysis. Although there are differences the most up regulated genes are similar in my analysis to the ones identified in Zhang et al. (2017), namely proteins related to nucleotide biosynthesis. The most down regulated genes are either related to fatty acid synthesis or related to metabolism of fructose, lactose or galactose which is similar to the results form Zhang et al. (2017). This is likely caused by the lack of any non-glucose sugars in the serum and the fatty acid synthesis could be down regulated in order to conserve energy.

# Summay & conclusions
In this analysis I have used DNA-seq data to produce both a long-read assembly using PacBio reads and a long- and short-read assembly using both Illumina and Nanopore reads. These assemblies were then evaluated and the PacBio assembly was chosen for further analyses. The assembly was then annotated and then the synteny, in comparison to the reference genome, was evaluated. Then the analysis moved on to the RNA-seq data which used for read mapping and then read counting. When this was completed the differential expression analysis could be completed and the most up/down regulated genes in serum compared to BHI could be identified the analysis was thus complete.

These genes were the same or similar genes to the ones identified in Zhang et al. (2017) which I would consider to be a success since the pipeline used in my analysis was not the same as the one used in Zhang et al. (2017). The quality of the PacBio assembly was not up to the same standard as the final assembly from Zhang et al. (2017) which used a much more elaborate method. However, this difference was small enough to still produce similar results which allowed me to reach similar conclusions as Zhang et al. (2017).

If I were to redo this analysis pipeline I would like to use Pilon/Racon to polish the assembly with Illumina/Nanopore reads. The Illumina reads would help to produce a higher quality assembly and the Nanopore reads could aid in gap-closing between contigs, resulting in a more accurate assembly. This would help improve the accuracy of the downstream analysis steps. Another analysis step I would like to add if I were to redo the analysis is to use at least one additional annotations software like eggNOG-mapper in order to produce a more comprehensive functional annotation of the assembly. 