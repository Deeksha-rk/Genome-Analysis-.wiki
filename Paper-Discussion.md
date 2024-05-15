# **INTRODUCTION:**
The paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” delves into the metabolic functions of unexplored bacterioplankton lineages found in hypoxic (low oxygen) areas also known as dead zones.This research shows how microbial communities in these regions contribute to the biochemical cycling.

# **SIGNIFICANCE:** 
In order to understand the roles of these lineages it is crucial to elucidate on the biochemical process in the hypoxic regions, this study also helps to know the microbial ecology and biogeochemistry in marine environments which are affected by human activities.This research aims to point the specific pathways and enzymatic activities unique to this group.

## 1.**DATA PREPROCESSING:**
The first step in any analysis is understanding the quality of the data, here the raw sequencing reads were subjected to quality control to remove the low quality reads, adapter sequences and artifacts.
Quality Control begins by examining the raw data which were produced by ILLUMINA technology.

**FASTQC:** This is a software tool which provides a detailed report about the quality of the raw data which is obtained from various high throughput sequencing technologies.[1](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

**TRIMMOMATIC**: It is a java based command line used to trim and clean fastqc files.This helps in removing adapters, primers and contaminated sequences to improve the quality of the fastQ files.[2](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)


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
The threshold I chose for leading : 20 ,trailing : 20 because it makes sure that there are only high-quality bases are kept at the start and at the end which is important for the alignment.Sliding window threshold is 4:15 which means that the quality is any 4 segment of read must be 15 or else the trimming occurs from the leftmost base.

Interpretation : Using FastQC we can detect the errors or issues with the data before moving to complex analysis.
Trimming helps to remove unwanted data such as adapters, low quality sequences.This will help in getting better accuracy of gene identification and genomic interpretations.For this study of bacterioplankton in the dead zone these steps are required to understand the genetic and metabolic diversity which give insights about the nutrient cycling under low oxygen conditions.

The FastQC files begin with a @ followed by a unique identifier for the sequence read.Each base in the nucleotide sequence is represented by a single character ( A, T ,G ,C or U ) , separater is represented by a + between the nucleotide sequence and quality scores.The quality of these is reads is given by the Phred score , the score lies between (30 - 40) 
About 323984 reads were dropped after trimming.This will lead to a better quality of data and reduce the likelihood of errors.
Quality after trimming were also very similar it lies between (29 - 40).

***

## **2.GENOME AND METAGENOME ASSEMBLY**

**MEGAHIT:** This is a process of reconstruction of the genomic sequence of multiple microbial species present in a complex environment.In this paper it is DNA assembly. The forward and the reverse strand have to aligned to get a whole genome.This process is used to assemble the read quality to contigs.[3](https://github.com/voutcn/megahit)

Interpretation: By assembling these bacterioplankton lineage we can understand the genetic adaptations that allow them to grow in regions with low oxygen.These are tiny but play a major role in the marine environment.They help in breaking down the organic materials, which helps in understanding their ecological roles.The output of the assembly is in the form of contigs(Contigs are reads which are obtained from overlapping genes) and according to our research paper we get around 28,080 contigs which are larger than 3000 base pairs ,however we cannot expect this kind of number when we run our assembly because we have a reduced dataset.The smaller the dataset the lower is the coverage which leads to smaller number of contigs.
Here I get 326499 contigs , total 235744141 bp.
Few intermediate ways were we get the assembly output is by doing a k-mer analysis which gives an estimation of the genome size and the repeated content.k-mers are short sequences which are extracted from the assembled contigs.

[image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/b7617c5e-2a48-48ee-8de9-a88c9dc9d6ef)

***

## **3.ASSEMBLY EVALUATION:** 

**METAQUAST:** This is an assessment tool for the assemblies , this gives an insight about the metagenome assembly as well as the number of contigs.This works well with multiple assemblies.We do this to check the quality of the assembly like the length of largest contig and calculate the statistics like N50 and L50.[4](https://quast.sourceforge.net/docs/manual.html)

Interpretation : Metaquast ensures that the genetic maps which we create of the bacterioplankton are accurate, this will allow researches to be more precise as to how this lineage can adapt and grow in environment with low oxygen levels.There might be metabolic pathways which help them survive in hypoxic conditions.
The assembler gives a number of statistical metrics such as N50,L50 here N50 represents the length of the contigs at which half of the entire assembly's bases can be found in contigs of this length or longer.Higher N50 values indicate longer contiguous assemblies.
L50 : These are the number of contigs which cover 50% of the total assembled bases.Lower the L50 values indicate a more contiguous assembly.

[image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/417bd9d0-7034-49df-9621-663dc0a58e2a)

***

## **4.BINNING :** 

**METABAT**: This is a tool used for binning, which groups various contigs into specific microbial genomes.Usually after sequencing we get a number of contigs of various lengths, METABAT helps in organising these contigs in bins which represent a distinct genome.[5](https://bitbucket.org/berkeleylab/metabat/wiki/Home)

Interpretation : These bacterioplankton cannot be grown in labs which restricts a research to study them completely, using this technique we can arrange the genomes from DNA sequence which were extracted from the marine environment.Reconstruction of these genomes which give a clear picture as to how they function.Here I was able to group contigs into a total of 26 bins.In order to get these bins the tool uses algorithms that merges coverage and nucleotide frequencies.Metabat usually uses two key features to sort contigs first one is coverage , which shows how many times the DNA has been sequenced.This determines how prevalent or abundant certain sections of DNA are in the sample.
The second algorithm which is the nucleotide frequencies looks at the occurrence of every possible combination of 4 nucleotides present in the DNA ,this is unique to different species which is useful comparing DNA of different microbial species.
The total number of contigs obtained with these bins sum upto 8276 and the number of contigs obtained from assembly was around 326499.This shows it is substantially less than the contigs from the assembly which implies that all contigs are not included in the bins.This could be due to many reasons such as contigs could be short or due to poor quality.
We can observe there are smaller number of contigs in the bins which explains that the software may not create additional bins.In order to create more number of bins we must utilise the entire DNA sequence which would produce more number of contigs and are longer.


<img width="203" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/f35830ee-a1fe-42d9-9770-09ff6ba3acf6">


***

## **5.BINNING EVALUATION :** 

**CheckM:** This tool is used to calculate the quality of completeness(by identification of conserved copy marker genes present in the bacterial and archaeal genomes) and contamination(is detected by assessing the presence of duplicated marker genes that are split across multiple contigs) of the genome .This provides us with a rough taxonomic id.[6](https://github.com/Ecogenomics/CheckM/wiki/Introduction)

Interpretation : By validating the completeness of the binning , we can explore many other genes that enable the bacterioplankton to survive in hypoxic regions.
Here binning_output8 and binning_output24 show 100% completeness and show low contamination indicating that these bins are well assembled, this indicates that DNA are from multiple different microbes.Some bins have lower completeness such as binning_output21 and binning_output13 which indicates that there are partial genomes.Some bins (Binning_output1 and Binning_output25)show higher train heterogeneity scores which suggests that there are subspecies within the same bin.
Most of the bins that were obtained show low levels of contamination and most of them appear complete.We could have compared the quality of the bins with those generated by other binning program to get to know about accuracy if we had the time.


<img width="1423" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/95b3d757-4452-4a64-a412-426ffdf7abf6">


***

## **6.ANNOTATION :**

PROKKA: This tool is used for annotating bacterial and archaeal genomes quickly and accurately.This combines both structural and functional annotation.The output of these analysis is in the form of .fna and .gff.[7](https://github.com/tseemann/prokka#invoking-prokka)

Interpretation : This is a process which adds details to the genome, they identify the genes and assign certain functions to them in order to understand how they interact with other genetic elements and what role it has in bacterioplankton.Identfying genes in this study will tell how they survive in marine ecosystem. Here it was able to identify the RNAs and repeated regions.

Parameters : -- kingdom 

***

## **7.PHYLOGENETIC PLACEMENT:** 

**PHYLOPHLAN:** This tool is used to construct the phylogentic tress based on the whole genome data.It helps to understand the evolutionary relationships of closely related species.[8](https://github.com/biobakery/phylophlan/wiki

Interpretation : This helps to know how closely related the different bacterioplankton species are in the dead zone.We can identify the traits which explains how the bacterioplankton adapt to low-oxygen condition.
Bins such as 3,6,13,14 have been assigned to specific taxonomic classifications ,they have a broad classification of classes like the Proteobacteria and Actinobacteria.Bin 14 is identified as some type of Rhrodobacteraceae bacterium.
Significant number of bins - 2,5 and 9 are noted as SGB which are not present in the database suggesting that these genomes share similarities with known genomes.These bins represent novel species that are not characterised yet.There are ways to improve these either by using a different approach or by targeted sequencing.
This result is more accurate than CheckM but lacks precision.If it leads to incorrect phylogenetic placement which can skew the perceived abundance of species ,potentially misleading to conclusions about the microbial composition in analysed DNA samples.This suggests that the bacteria cannot survive in the dead zone.

<img width="722" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/505ed34f-ee78-43ec-8c76-980fdcac2cf7">


***

## **8.MAPPING :**

**BWAMAPPING:** Tool used for mapping RNA sequence to the genome for understanding the expression of the genes.[9](https://bio-bwa.sourceforge.net/bwa.shtml)

Interpretation : This helps to align the sequence reads to the reference genome or contigs obtained from assembly.This is the part which examines the  RNA reads from oxygen rich and poor environment(oxic and hypoxic) and gives insights as to how genes respond.We map the RNA to the bins and use samtools to convert sam files to bam files to conserve the space.


<img width="604" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/6c1ccbe5-1502-4ccc-a760-31c18f38df64">


***

## **9.READ COUNTING :** 

**HTSEQ:** This is used to know how many reads are mapped to the genes.[10](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)

Interpretation : in this paper HTSeq was used to analyse the RNA -Seq data , the counts from this tool helps in understanding the changes in different environmental conditions, researches were able to answer which genes were responsive to oxygen availability(about the adaptations in oxic or hypoxic conditions) 

Few counts : 

![image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/95a8fe02-2a4a-4259-b7b9-a7801475a6b3)
![image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/a4f2a459-e2c5-49a3-8e12-72040071a2ca)
![image](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/11aeec06-a2a9-4a9b-b2d4-d951fa300dd5)



***

**Conclusion :** The key genes which are responsible for adaptations in the hypoxic conditions are the SAR406(expresses genes for nitrate reduction and reduction to ammonia) and SAR202(expression related to nitrate and reduction in nitrate oxide) clade.MGII(Marine Group ii of Eukarchaeota ) this can adapt to hypoxic environment because of the nitrogen cycling which do not need oxygen.




***

# **REFRENCES:** 
1.[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
2.[Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
3.[Megahit](https://github.com/voutcn/megahit)
4.[MetaQuast](https://quast.sourceforge.net/docs/manual.html)
5.[MetaBat](https://bitbucket.org/berkeleylab/metabat/wiki/Home)
6.[CheckM](https://github.com/Ecogenomics/CheckM/wiki/Introduction)
7.[Prokka](https://github.com/tseemann/prokka#invoking-prokka)
8.[Phylophlan](https://github.com/biobakery/phylophlan/wiki)
9.[BWA](https://bio-bwa.sourceforge.net/bwa.shtml)
10.[HTSeq](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)