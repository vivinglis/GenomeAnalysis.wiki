This project is based on the paper by Thrash et al (2017): 
[Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://doi.org/10.1128/mBio.01017-17)

Supplementary information can be found [here](https://figshare.com/articles/dataset/Supplemental_files_and_figures_for_Thrash_et_al_2017/12055989).

General aims:
Identify species present, and find out what they're actually doing (metabolism).

### General Pipeline:
* Quality control of raw reads (paper: ??, I will use: fastqc), _Time: 15 mins_
* Trim reads (paper: scythe and sickle Q<30, student manual: trimmomatic, I will use: sickle and scythe), _Time: 15 mins_
* Quality control of trimmed reads (paper: ??, I will use: fastqc), _Time: 1h_
* Assembly (paper: IDBA-UD, I will use: megahit), _Time: 16h (2 cores)_
* Quality control of assembly (paper: ??, I will use: QUAST), _Time: 45 mins (2 cores)_
* Binning (paper: manual binning using ESOM???, I will use:metabat), _Time: 30 mins (2 cores)
* Quality control of binning (paper: checkM, see supplementary information for details), _Time: 2h (2 cores)_
* Functional annotation; mapping RNAseq data to genome (paper: bwa, prokka - bacterial genomes), _Time: 6h (2 cores)_
* Phylogenetic reconstruction , _Time: 1h (2 cores)_

There are two major time bottlenecks - assembly (6 hours) and functional annotation (also 6 hours).

### Deadlines
* w 14: Project Plan - deadline met.
* w 15: Assembly - will need to work over the weekend to meet the deadline.
* w 16: Binning
* w 17: Binning QC and RNA mapping
* w 18: Phylogenetic reconstruction


### Analyses & Grading Criteria

Paper IV - Thrash et al. 2017
Basic analyses:
* Reads preprocessing: trimming + quality check (before and after)
* Metagenome assembly.
* Binning.
* Quality check of assembly and bins.
* Basic phylogenetic placement of bins (Taxonomic ID).
* Functional annotation
* Analysis of activity (expression level) of different bins.

Extra analyses:
* Abundance of different organisms/bins.
* Refine taxonomic ID of assembled genomes.
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chosen gene groups (i.e: respiratory genes, genes
involved in carbohydrate metabolism, etc).
* Comparisons across bins (pathways, expression certain genes groups, etc).
* Comparative genomics of bins
* Ortholog gene clustering of bins
