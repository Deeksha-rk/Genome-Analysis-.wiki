# **INTRODUCTION:**
The paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” delves into the metabolic functions of unexplored bacterioplankton lineages found in hypoxic (low oxygen) areas also known as dead zones.This research shows how microbial communities in these regions contribute to the biochemical cycling.

# **SIGNIFICANCE:** 
In order to understand the roles of these lineages it is crucial to elucidate on the biochemical process in the hypoxic regions, this study also helps to know the microbial ecology and biogeochemistry in marine environments which are affected by human activities.This research aims to point the specific pathways and enzymatic activities unique to this group.

## 1.**DATA PREPROCESSING:**
The first step in any analysis is understanding the quality of the data, here the raw sequencing reads were subjected to quality control to remove the low quality reads, adapter sequences and artifacts.
Quality Control begins by examining the raw data which were produced by ILLUMINA technology.

**FASTQC:** This is a software tool which provides a detailed report about the quality of the raw data which is obtained from various high throughput sequencing technologies.

**TRIMMOMATIC**: It is a java based command line used to trim and clean fastqc files.This helps in removing adapters, primers and contaminated sequences to improve the quality of the fastQ files.

DNA Trimmed : 

<img width="923" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/647807d9-c786-4575-a8c3-ddb874ae1964">

RNA Untrimmed : 

<img width="947" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/fe88fdce-a420-4e09-be1f-333bed16e83d">

RNA Trimmed : 

Per base quality of paired RNA trimmed sample.(SRR4342137_1P)

<img width="881" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/e5b128e3-a235-4ad4-9394-f2184af30cba">

Per base quality of paired RNA trimmed sample.(SRR4342137_1U)

<img width="913" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/2766daac-2681-47cc-8ed2-c5dfdf36a89f">

Parameters : 
The threshold I chose for leading : 20 , trailing : 20 because it makes sure that there are only high-quality bases are kept at the start and at the end which is important for the alignment.Sliding window threshold is 4:15 which means that the quality is any 4 segment of read must be 15 or else the trimming occurs from the leftmost base.

Interpretation : The FastQC files begin with a @ followed by a unique identifier for the sequence read.Each base in the nucleotide sequence is represented by a single character ( A, T ,G ,C or U ) , separater is represented by a + between the nucleotide sequence and quality scores.The quality of these is reads is given by the Phred score - 
About 323984 reads were dropped after trimming.This will lead to a better quality of data and reduce the likelihood of errors.
Quality after trimming.



## **2.GENOME AND METAGENOME ASSEMBLY**

**MEGAHIT:** This is a process of reconstruction of the genomic sequence of multiple microbial species present in a complex environment.In this paper it is DNA assembly. The forward and the reverse strand have to aligned to get a whole genome.This process is used to assemble the read quality to contigs.

Interpretation: Contigs are reads which are obtained from overlapping genes and according to our research paper we get around 28,080 contigs which are larger than 3000 base pairs ,however we cannot expect this kind of number when we run our assembly because we have a reduced dataset.The smaller the dataset the lower is the coverage which leads to smaller number of contigs.
Here I get 326499 contigs , total 235744141 bp.
Few intermediate ways were we get the assembly output is by doing a k-mer analysis which gives an estimation of the genome size and the repeated content.k-mers are short sequences which are extracted from the assembled contigs.

![image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/b7617c5e-2a48-48ee-8de9-a88c9dc9d6ef)

## **3.ASSEMBLY EVALUATION:** 

**METAQUAST:** This is an assessment tool for the assemblies , this gives an insight about the metagenome assembly as well as the number of contigs.This works well with multiple assemblies.
We do this to check the quality of the assembly like the length of largest contig and calculate the statistics like N50 and L50.

Interpretation : The assembler gives a number of statistical metrics such as N50,L50 here N50 represents the length of the contigs at which half of the entire assembly's bases can be found in contigs of this length or longer.Higher N50 values indicate longer contiguous assemblies.
L50 : These are the number of contigs which cover 50% of the total assembled bases.Lower the L50 values indicate a more contiguous assembly.


[image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/417bd9d0-7034-49df-9621-663dc0a58e2a)


Questions : 

_1.What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?_

It begins with a @ followed by a unique identifier for the sequence read.Each base in the nucleotide sequence is represented by a single character ( A, T ,G ,C or U ) , separater is represented by a + between the nucleotide sequence and quality scores.

2.What is read preprocessing?

Read preprocessing consists of few steps applied to raw data.
Quality Control 
Read Trimming 
Read Filtering 
Error Correction 
Duplication Removal 
Adapter Trimming 
Paired-end read Mapping 


_3. What parameters are of interest when looking into read quality?_

Per -base sequence quality , Sequence length , GC content , Presence of adapter sequence and Read duplication rate.

_4. How is the quality of your data?_
The Phred score determines the quality of the data , here the score 


_5. How important is read preprocessing for downstream analyses and why?_

Read preprocessing is important in downstream analyses because it helps with accuracy and reliability ,Bias reduction ,Enhanced Sensitivity , improved alignment and assembly and minimised batch effects.

_6 .What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?_

Fails can be caused due to low- quality bases which can be a result from sequencing errors, poor sample or due to overrepresented sequences such as adapter sequences, PCR primers etc.One more reason can be because of high levels of repeated sequences.



**### _READS PREPROCESSING:_**

7. How many reads have been discarded after trimming?

323984 reads were dropped after trimming.

8. How can this affect your future analyses and results?

Removing adapters and low quality bases would enhance the results ,leading to better accuracy and reducing likelihood of errors.This could also impact in data loss especially in case of smaller transcriptome, even if a portion of data is discarded a majority of reads would still be retained, minimising the effects on the analysis.

9. How is the quality of your data after trimming?


 
10. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?

The threshold I chose for leading : 20 , trailing : 20 because it makes sure that there are only high-quality bases are kept at the start and at the end which is important for the alignment.Sliding window threshold is 4:15 which means that the quality is any 4 segment of read must be 15 or else the trimming occurs from the leftmost base.




## **2.GENOME AND METAGENOME ASSEMBLY**

**MEGAHIT:**This is a process of reconstruction of the genomic sequence of multiple microbial species present in a complex environment.In this paper it is DNA assembly. The forward and the reverse strand have to aligned to get a whole genome.This process is used to assemble the read quality to contigs.

11. What does it mean to assemble genomic reads and what should the output be?

Genomic read assembly means to process of reconstruction the original DNA sequence from short sequencing reads.The goal is to piece together overlapping reads to generate longer contiguous sequence that represent the underlying genomic regions.

12. What information can you get from the plots and reports given by the assembler (if you get any)?

As per my knowledge we do not get any plots as such but there are statistics which gives information about the N50,L50 and the number of contigs.

13. What intermediate steps generate informative output about the assembly?
One of them is the k-mer analysis which helps in estimation of the genome size, evaluate repeat content.From running the assembly an intermediate contigs file which has information about the contigs assembled from the de Bruijn graph of order k.These can be converted into different formats for visualisation.

14. How many contigs do you expect? How many do you obtain?

According to the research paper we get around 28,080 contigs which are larger than 3000 base pairs ,however we cannot expect this kind of number when we run our assembly because we have a reduced dataset.The smaller the dataset the lower is the coverage which leads to smaller number of contigs.
Here I get 326499 contigs , total 235744141 bp.

_15. What are “contigs”, “unitigs” and “scaffolds”?_

Contigs: contiguous sequence of DNA assembled from overlapped reads.
Unitigs : Unique sequences of DNA that represent non-repetitive regions in the genome.
Scaffolds: Ordered and oriented sets of contigs connected by gaps.

_16. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?_

They are short subsequences of length k extracted from from sequencing reads or assembled contigs.Smaller k size improves the sensitivity for detecting the overlaps , on the other hand larger k size reduces the ambiguity but may lead to decreased sensitivity for detecting overlaps.

_17.Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_

It helps to identify and correct errors in sequencing reads before assembly, this improves accuracy.

_19. What does it mean that coverage of a genome is 98% at depth of 40X?_

A coverage of 98% at a depth of 40X indicates that 98% of the genome has been sequenced with an average depth of 40X.

_20. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?_

It might contain other letters such as N ( ambiguous base) which represents regions where the base cannot be confidently determined due to sequencing errors or gaps in the assembly.Other non-standard letters may indicate sequencing artifacts or contaminants.



## **3.ASSEMBLY EVALUATION:** 

**METAQUAST:** This is an assessment tool for the assemblies , this gives an insight about the metagenome assembly as well as the number of contigs.This works well with multiple assemblies.
We do this to check the quality of the assembly like the length of largest contig and calculate the statistics like N50 and L50.


_21. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three._

Commonly used metrics are N50 and L50 , N50 : This is statistical measure that represents the contiguity of an assembly and is defined as the length of the contig at which 50% of the total assembled bases are contained in contigs of equal or greater length.Higher N50 values indicate longer contiguous assemblies.

L50: This is the number of contigs needed to cover 50% of the total assembled bases.Lower L50 values indicate a more contiguous assembly.

![image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/417bd9d0-7034-49df-9621-663dc0a58e2a)


## **4.BINNING :** 

**METABAT**: This is a tool used for binning the different contigs into individual genome .binning is used when we have to group contigs into the same microbial genome.
After the assembly we get different lengths of contigs which need to be sorted and then reconstruct the genomes.A total of 26 bins were obtained.

_24. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they?_

The bins which are generated using Metabat represent groups of contigs that are derived from the same microbial species or genomic fragment within a sample.This uses a clustering algorithm that integrates contig coverage information and tetra nucleotide frequency to group contigs into bins.The binning approach allows for the separation and identification of individual microbial genomes.
Coverage tells about the number of reads which were made available for each base inside a contig.Tetranucleotide frequency displays how frequently a particular sequence can be found in genome.

25. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.
<img width="203" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/f35830ee-a1fe-42d9-9770-09ff6ba3acf6">

a. Do the numbers add up?

b. Is this expected? What does it mean?


The software might not be able to generate extra bins which could be the reasons for the lower length of contigs in the assembly.Amore effective assembly which uses the entire DNA sequence would result in both longer contig length and coverage.This will lead to the generation of more number of bins.

## **5.BINNING EVALUATION :** 

**CheckM:** This tool is used to calculate the quality of completeness and contamination of the genome.This provides us with a rough taxonomic id.

26. How does CheckM estimate the completeness of your genomes? And the contamination values?** Do you think this reflects the actual completeness and contamination of your genomes?**

CheckM estimates the completeness of this genome by identifying the presence of conserved single copy marker genes that are present in all bacterial and archaeal genomes.Contamination is detected by assessing the presence of duplicated marker genes that are split across multiple contigs.

_27. What is the difference between the estimates of “contamination” and “heterogeneity”?_

Contamination refers to the presence of foreign DNA from other microbial genomes in the assembled genome while on the other hand heterogeneity refers to the presence of genetic variation with a population or microbial community.

_28. Is it useful to have a rough ID of your assembled genome? Why?_

Yes ,it is useful because it helps in understanding the microbial ecosystem functions and predicting the metabolic potential.This also facilitates the downstream analyses such as pathway reconstruction , gene annotation etc.

<img width="1423" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/95b3d757-4452-4a64-a412-426ffdf7abf6">

Most of the bins that were obtained show low levels of contamination and most of them appear complete.We could have compared the quality of the bins with those generated by other binning program to get to know about accuracy if we had the time.

## **6.ANNOTATION :**

PROKKA: This tool is used for annotating bacterial and archaeal genomes quickly and accurately.The output of these analysis is in the form of .fna and .gff

_29. What is the difference between structural and functional annotation?_

Structural annotation involves identification and predicting genomic features such as genes,CDS,non-coding RNA and repetitive sequences within a genome.
Functional Annotation aims to infer biological significance and potential roles of genes ,proteins and other genomic elements by comparing them to known databases.

_30. What types of features are detected by the software? Would you trust the prediction of some features over others and why?_

Software can detect CDS ,non coding RNA, regulatory elements and other structural elements(introns and exons), i would trust few features such as well-conserved protein coding genes, features like non coding regulatory elements may need a few experimental validation.

31. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?

No here we do not get the same number of features because the dataset was reduced.

_32.Why is it more difficult to do the functional annotation in eukaryotic genomes?_

Few factors are responsible for this such as larger genome size,complex gene structure(introns, exons, alternative splicing) and genomic variability.

33. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

Presence of more number of these proteins indicate gaps in understanding gene function or presence of novel genes with uncharacterised roles.To tackle this problem we can do experimental validation,comparitive genomics, functional assays.

34.How can you evaluate the quality of the obtained functional annotation?
Either we can use a different software to check the quality and see if the results are consistent or we could consider the e-value when assessing for the significance of the results, lower e-value indicates that results are likely to be significant.

Prokka analysis not only identifies a large number of contigs but also functional elements like RNA and repeated regions.There is a clear correlation between the number of bases in a bin and coding sequence.Some sequences could not be matched to known proteins.


## **7.PHYLOGENETIC PLACEMENT:** 

**PHYLOPHLAN:** This tool is used to construct the phylogentic tress based on the whole genome data.It helps to understand the evolutionary relationships of closely related species.

38. How precise are the taxonomic IDs you got?
Some bins are classified at high taxonomic levels - bacteria or broad category such as Proteobacteria AND Actinobacteria.But this lacks to give information about the low level classification such as species and genus.Some bins do not exactly match any species genome bin in the database, this reflects a limitation in the precision of taxonomic ID's due to incomplete or absence in the database.
a. How could you improve them?
Maybe further sequencing - suing different approaches or targeted sequencing can provide additional information.
b. What are the implications of erroneous IDs to the analyses?
Erroneous IDs can impact various aspects of research : they can lead to incorrect assumptions about the ecological roles of organisms.
In public health , precise identification of pathogens is crucial for diagnosis and epidemiology can result in inappropriate treatments.


This result is more accurate than CheckM but lacks precision.If it leads to incorrect phylogenetic placement which can skew the perceived abundance of species ,potentially misleading to conclusions about the microbial composition in analysed DNA samples.This suggests that the bacteria cannot survive in the dead zone.

<img width="722" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/505ed34f-ee78-43ec-8c76-980fdcac2cf7">


## **8.MAPPING :**

**BWAMAPPING:** Tool used for mapping RNA sequence to the genome for understanding the expression of the genes.

39. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?

SAM files are test-based files used to store sequence alignment information , such as alignment positions of sequencing reads to a reference genome, they have detailed record of reads, ID,alignment position, mapping quality etc.
BAM files are advantageous than SAM files because they reduce the storage and improve computational efficiency.BAM files are made for large-scale sequence alignment task such as mapping, variant calling and transcriptome analysis.

40. What percentage of your reads map back to your contigs? Why do you think that is?

41. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

It can be caused due to sequencing errors - base substitution ,insertions ,deletions.Alternative splicing.

42.Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?

They might not align due to presence of adapter sequences,PCR duplicates or low-quality reads that fail quality control filters.
The genes which are not aligned is influenced by the type of sequencing data being mapped such as RNA-seq,DNA -seq or other sequencing application which may target different genomic features and regions of interest.

43. What do you interpret from your read coverage differences across the genome?
Differences in the transcription activity of bins can explain the variations in bin percentages, without comparing these with dna mapping we cannot say if they change the read coverage are due to variations in RNA or DNA levels.

44. Do you see big differences between replicates?



## **9.READ COUNTING :** 

**HTSEQ:** This is used to know how many reads are mapped to the genes.

49. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

Metagenomics project often involve the analysis of complex microbial communities with high diversity and limited sample sizes.The data may not offer enough statistical power for robust differential expression analysis for reasons like high diversity ,low abundance and technical variation.

50.What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?



# **REFRENCES:** 