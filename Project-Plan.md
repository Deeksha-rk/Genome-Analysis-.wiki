**Overview** 

The aim of the study outlined in the paper **"Metabolic role of uncultivated bacterioplankton lineages in the northern Gulf of Mexico"** was to explain the metabolic potential of uncultivated Bacterioplankton lineages such as **marine group II Euryarchaeota, SAR406, SAR202** in hypoxic areas(the northern Gulf of Mexico), these regions have **low dissolved oxygen** known as **dead zones**.The study used metagenomics and metatransciptomics approach to retrieve high quality genomes which are associated with **anoxic environment** to find the metabolic activity of the uncultivated bacterioplankton.

**Analytic tools used in this paper**

* Metagenomics and Metatranscriptomics
* Trimming 
* Assembly  
* Binning 
* Quality Assessment 
* Annotation 
* Phylogenetic placement of bins 



Step | Analysis | Software | Time
-- | -- | -- | --
1 | Quality Assessment | FastQC | UPPMAX(30 minutes)
2 | Trimming | Trimmomatic | ~ 3 - 4 hours ( 2 cores)
3 | Assembly | Canu / PacBio | Few days to a week (3 cores)
4 | Binning | Metabat | 30 minutes(3 cores)
5 | Evaluation of bins | CheckM | ~2 -3 hours(2 cores)
6 | Annotation | Prokka | ~ 1 hour(2 cores)
7 | Mapping | BWA | ~ 4 - 6 hours (2 cores)
8 | Phylogenetic Placement of bins | PhyloPhlan | ~ 6 hours ( 2 cores)
9 | Gene expression analysis | HTseq | ~ 8 hours ( 2 cores)
10 | Visualization | R /Python librarie(matplotlib, seaborn) | < 20 minutes

**Time span**

DAY | TASK | STEP
-- | -- | --
28/3/2024 | Project Plan |  
12/4/2024 | Trimming and Assembly | 1, 2 and 3 
18/4/2024 | Binning and Evaluation of Bins | 4 and 5
25/4/2024 | Annotation and Mapping | 6 and 7
30/4/2024 | PhyloPhlan and HTseq | 8 and 9
2/5/2024 | Visualization | 10

**Work Flow** 

![Flow chart  drawio](https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/c664b368-22cf-40db-8ee6-88956091cf01)






**Data**  
The dataset used in this work includes DNA and RNA sequences. The original dataset is relatively large and it is not possible to process it in a reasonable amount of time, for that reason only a small portion of the dataset is used for analysis. Here, six samples were collected from both oxic and hypoxic areas to better understand the metabolic process; however, only two of the samples D1 and D3 were used in this experiment. The oxic and hypoxic date for DNA sequences is from SAMN05791315 to SAMN05791320 and for RNA it is from SAMN05791321 to SAMN05791326.


**Data Management**

<img width="513" alt="image" src="https://github.com/Deeksha-rk/Genome-Analysis-/assets/55059432/097df10d-d778-4cb0-bf76-25c89423bf77">












