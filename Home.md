Welcome to the GenomeAnalysis wiki!


## Project Plan

This project is based on the paper by Thrash et al (2017): 
[Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://doi.org/10.1128/mBio.01017-17)

Supplementary information can be found [here](https://figshare.com/articles/dataset/Supplemental_files_and_figures_for_Thrash_et_al_2017/12055989).

General aims:
Identify species present, and find out what they're actually doing (metabolism).

General Pipeline:
* Quality control of raw reads (paper: ??, I will use: fastqc), _**Time: 15 mins**_
* Trim reads (paper: scythe and sickle Q<30, student manual: trimmomatic, I will use: sickle and scythe), **Time: 15 mins**
* Quality control of trimmed reads (paper: ??, I will use: fastqc), **Time: 1h**
* Assembly (paper: IDBA-UD, I will use: megahit), **Time: 6h (2 cores)**
* Quality control of assembly (paper: ??, I will use: QUAST), **Time: 45 mins (2 cores)**
* Binning (paper: manual binning using ESOM???, I will use:metabat), **Time: 30 mins (2 cores)**
* Quality control of binning (paper: checkM, see supplementary information for details), **Time: 2h (2 cores)**
* Functional annotation; mapping RNAseq data to genome (paper: bwa), **Time: 6h (2 cores)**
* Phylogenetic reconstruction (prokka - bacterial genomes), **Time: 1h (2 cores)**

