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

[image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/b7617c5e-2a48-48ee-8de9-a88c9dc9d6ef)

## **3.ASSEMBLY EVALUATION:** 

**METAQUAST:** This is an assessment tool for the assemblies , this gives an insight about the metagenome assembly as well as the number of contigs.This works well with multiple assemblies.
We do this to check the quality of the assembly like the length of largest contig and calculate the statistics like N50 and L50.

Interpretation : The assembler gives a number of statistical metrics such as N50,L50 here N50 represents the length of the contigs at which half of the entire assembly's bases can be found in contigs of this length or longer.Higher N50 values indicate longer contiguous assemblies.
L50 : These are the number of contigs which cover 50% of the total assembled bases.Lower the L50 values indicate a more contiguous assembly.

[image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/417bd9d0-7034-49df-9621-663dc0a58e2a)

## **4.BINNING :** 

**METABAT**: This is a tool used for binning, which groups various contigs into specific microbial genomes.Usually after we sequence we get a number of contigs of various lengths, METABAT helps in organising these contigs in bins which represent a distinct genome.

Interpretation : Here I was able to group contigs into a total of 26 bins.In order to get these bins the tool uses algorithms that merges coverage and nucleotide frequencies.Metabat usually uses two key features to sort contigs first one is coverage , which shows how many times the DNA has been sequenced.This determines how prevalent or abundant certain sections of DNA are in the sample.
The second algorithm which is the nucleotide frequencies looks at the occurrence of every possible combination of 4 nucleotides present in the DNA ,this is unique to different species which is useful comparing DNA of different microbial species.
The total number of contigs obtained with these bins sum upto 8276 and the number of contigs obtained from assembly was around 326499.This shows it is substantially less than the contigs from the assembly which implies that all contigs are not included in the bins.This could be due to many reasons such as contigs could be short or due to poor quality.
We can observe there are smaller number of contigs in the bins which explains that the software may not create additional bins.In order to create more number of bins we must utilise the entire DNA sequence which would produce more number of contigs and are longer.


<img width="203" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/f35830ee-a1fe-42d9-9770-09ff6ba3acf6">


## **5.BINNING EVALUATION :** 

**CheckM:** This tool is used to calculate the quality of completeness(by identification of conserved copy marker genes present in the bacterial and archaeal genomes) and contamination(is detected by assessing the presence of duplicated marker genes that are split across multiple contigs) of the genome .This provides us with a rough taxonomic id.

Interpretation : Here binning_output8 and binning_output24 show 100% completeness and show low contamination indicating that these bins are well assembled, microbial genome this indicates that DNA are from multiple different microbes.Some bins have lower completeness such as binning_output21 and binning_output13 which indicates that there are partial genomes.Some bins (Binning_output1 and Binning_output25)show higher train heterogeneity scores which suggests that there are subspecies within the same bin.
Most of the bins that were obtained show low levels of contamination and most of them appear complete.We could have compared the quality of the bins with those generated by other binning program to get to know about accuracy if we had the time.


<img width="1423" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/95b3d757-4452-4a64-a412-426ffdf7abf6">


## **6.ANNOTATION :**

PROKKA: This tool is used for annotating bacterial and archaeal genomes quickly and accurately.The output of these analysis is in the form of .fna and .gff



## **7.PHYLOGENETIC PLACEMENT:** 

**PHYLOPHLAN:** This tool is used to construct the phylogentic tress based on the whole genome data.It helps to understand the evolutionary relationships of closely related species.

Interpretation : Bins such as 3,6,13,14 have been assigned to specific taxonomic classifications ,they have a broad classification of classes like the Proteobacteria and Actinobacteria.Bin 14 is identified as some type of Rhrodobacteraceae bacterium.
Significant number of bins - 2,5 and 9 are noted as SGB which are not present in the database suggesting that these genomes share similarities with known genomes.These bins represent Novel species that are not characterised yet.There are ways to improve these either by using a different approach or by targeted sequencing.
This result is more accurate than CheckM but lacks precision.If it leads to incorrect phylogenetic placement which can skew the perceived abundance of species ,potentially misleading to conclusions about the microbial composition in analysed DNA samples.This suggests that the bacteria cannot survive in the dead zone.

<img width="722" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/505ed34f-ee78-43ec-8c76-980fdcac2cf7">


## **8.MAPPING :**

**BWAMAPPING:** Tool used for mapping RNA sequence to the genome for understanding the expression of the genes.





## **9.READ COUNTING :** 

**HTSEQ:** This is used to know how many reads are mapped to the genes.

49. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

Metagenomics project often involve the analysis of complex microbial communities with high diversity and limited sample sizes.The data may not offer enough statistical power for robust differential expression analysis for reasons like high diversity ,low abundance and technical variation.

50.What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?



# **REFRENCES:** 