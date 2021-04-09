Welcome to the GenomeAnalysis wiki!


## Project Plan

This project is based on the paper by Thrash et al (2017): 
[Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://doi.org/10.1128/mBio.01017-17)

Supplementary information can be found [here](https://figshare.com/articles/dataset/Supplemental_files_and_figures_for_Thrash_et_al_2017/12055989).

General aims:
Identify species present, and find out what they're actually doing (metabolism).

General Pipeline:
* Quality control of raw reads (paper: ??, I will use: fastqc)
* Trim reads (paper: scythe and sickle Q<30, student manual: trimmomatic, I will use: sickle and scythe)
* Quality control of trimmed reads (paper: ??, I will use: fastqc)
* Assembly (paper: IDBA-UD, I will use: megahit)
* Quality control of assembly (paper: ??, I will use: QUAST)
* Binning (paper: manual binning using ESOM???, I will use:metabat)
* Quality control of binning (paper: checkM, see supplementary information for details)
* Functional annotation; mapping RNAseq data to genome (paper: bwa)
* Phylogenetic reconstruction (prokka - bacterial genomes)



*** This is all I've had time to do as of 2021-04-09, will continue with project plan next week. ***