**INTRODUCTION:**
The paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” analyses the metabolic activities of the uncultivated bacterioplankton lineages in the northern Gulf of Mexico, specifically which are in the hypoxic regions also known as the " Dead Zones" .This studies shows that microbial communities inhabiting in these regions help in biochemical cycling.

**SIGNIFICANCE:**
To understand the roles of these uncultivated bacterioplankton lineages is very important for elucidating the biochemical process in the hypoxic regions , the results from these studies could contribute to the knowledge of microbial ecology, biogeochemistry etc in the marine environment which can be impacted by the antrhopogenic(environmental changes caused by people) activities.

The research focuses on identifying the metabolic pathways and enzymatic activities associated with this particular lineage.



**DATA PREPROCESSING:**
The first step in any analysis is understanding the quality of the data, here the raw sequencing reads were subjected to quality control to remove the low quality reads, adapter sequences and artifacts.
QC begins with assesing the raw sequins which are generated using ILLUMINA .Here FastQC is used as software tool to get a detailed report on per-base sequence quality , GC content and adapter contamination.


Questions : 

_1.What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?_

It begins with a @ followed by a unique identifier for the sequence read.Each base in the nucleotide sequence is represented by a single character ( A, T ,G ,C or U ) , separater is represented by a + between the nucleotide sequence and quality scores.

_2.What is read preprocessing?_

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


_5. How important is read preprocessing for downstream analyses and why?_

Read preprocessing is important in downstream analyses because it helps with accuracy and reliability ,Bias reduction ,Enhanced Sensitivity , improved alignment and assembly and minimised batch effects.

_6 .What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?_

Fails can be caused due to low- quality bases which can be a result from sequencing errors, poor sample or due to overrepresented sequences such as adapter sequences, PCR primers etc.One more reason can be because of high levels of repeated sequences.


_READS PREPROCESSING: _

7. How many reads have been discarded after trimming?
8. How can this affect your future analyses and results?
9. How is the quality of your data after trimming?
10. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?


**METAGENOME ASSEMBLY:**
This is a process of reconstruction of the genomic sequence of multiple microbial species present in a complex environment.In this paper it is DNA assembly. The forward and the reverse strand have to aligned to get a whole genome.


_GENOME AND METAGENOME ASSEMBLY_

11. What does it mean to assemble genomic reads and what should the output be?

Genomic read assembly means to process of reconstruction the original DNA sequence from short sequencing reads.The goal is to piece together overlapping reads to generate longer contiguous sequence that represent the underlying genomic regions.

12. What information can you get from the plots and reports given by the
assembler (if you get any)?
13. What intermediate steps generate informative output about the assembly?
14. How many contigs do you expect? How many do you obtain?

_15. What are “contigs”, “unitigs” and “scaffolds”?_

Contigs: contiguous sequence of DNA assembled from overlapped reads.
Unitigs : Unique sequences of DNA that represent non-repetitive regions in the genome.
Scaffolds: Ordered and oriented sets of contigs connected by gaps.

_16. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?_

They are short subsequences of length k extracted from from sequencing reads or assembled contigs.Smaller k size improves the sensitivity for detecting the overlaps , on the other hand larger k size reduces the ambiguity but may lead to decreased sensitivity for detecting overlaps.

_17.Some assemblers can include a read-correction step before doing the assembly. What is this step doing?_

It helps to identify and correct errors in sequencing reads before assembly, this improves accuracy.

18. Do you expect the same result between different assemblers, for the same data?

The results would vary every time we use a different assembler .


_19. What does it mean that coverage of a genome is 98% at depth of 40X?_

A coverage of 98% at a depth of 40X indicates that 98% of the genome has been sequenced with an average depth of 40X.

_20. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?_

It might contain other letters such as N ( ambiguous base) which represents regions where the base cannot be confidently determined due to sequencing errors or gaps in the assembly.Other non-standard letters may indicate sequencing artifacts or contaminants.


ASSEMBLY EVALUATION: 

_21. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three._

Commonly used metrics are N50 and L50 , N50 : This is statistical measure that represents the contiguity of an assembly and is defined as the length of the contig at which 50% of the total assembled bases are contained in contigs of equal or greater length.Higher N50 values indicate longer contiguous assemblies.

L50: This is the number of contigs needed to cover 50% of the total assembled bases.Lower L50 values indicate a more contiguous assembly.

22. How does your assembly compare with the reference assembly? What could
have caused the differences?
23. Why do you think your assembly is better/worse than the public one?


BINNING : 

