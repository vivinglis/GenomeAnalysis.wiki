# GenomeAnalysis Wiki

What to include in the wiki:

* A section for each analysis you run (quality control, assembly, RNA mapping, etc) with explanations on methods you are using, the results you got, a short discussion about them, etc
* Any general thoughts, discussions, speculation, etc that you may have about the project and your overall results
* BIOLOGICAL INTERPRETATIONS OF RESULTS

## Project Plan

This project is based on the paper by Thrash et al (2017): 
[Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://doi.org/10.1128/mBio.01017-17)

Supplementary information can be found [here](https://figshare.com/articles/dataset/Supplemental_files_and_figures_for_Thrash_et_al_2017/12055989).

General aims:
Identify species present, and find out what they're actually doing (metabolism).

### General Pipeline:
* Quality control of raw reads (paper: ??, I will use: fastqc), _Time: 15 mins_
* Trim reads (paper: scythe and sickle Q<30, student manual: trimmomatic, I will use: sickle and scythe), _Time: 15 mins_
* Quality control of trimmed reads (paper: ??, I will use: fastqc), _Time: 1h_
* Assembly (paper: IDBA-UD, I will use: megahit), _Time: 6h (2 cores)_
* Quality control of assembly (paper: ??, I will use: QUAST), _Time: 45 mins (2 cores)_
* Binning (paper: manual binning using ESOM???, I will use:metabat), _Time: 30 mins (2 cores)
* Quality control of binning (paper: checkM, see supplementary information for details), _Time: 2h (2 cores)_
* Functional annotation; mapping RNAseq data to genome (paper: bwa), _Time: 6h (2 cores)_
* Phylogenetic reconstruction (prokka - bacterial genomes), _Time: 1h (2 cores)_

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


### Data Management

Below is a suggested data structure - edit accordingly.

* > genome_analyses/
* > ├── analyses
* > │ ├── 01_preprocessing
* > │ │ ├── trimming_software
* > │ │ │ ├── conditionA.trim.fastq.gz -> ../../../data/trimmed_data/SRR00001.trimmed.fastq.gz
* > │ │ │ └── conditionB.trim.fastq.gz -> ../../../data/trimmed_data/SRR00002.trimmed.fastq.gz
* > │ │ ├── fastqc_raw
* > │ │ │ └── fastqc_report.txt
* > │ │ └── fastqc_trim
* > │ │ └── fastqc_report.txt
* > │ ├── 02_genome_assembly
* > │ │ ├── assembly_softwareA_settingsX
* > │ │ └── assembly_softwareB_settingsX
* > │ └── 03_structural_annotation
* > │ └── annotation_software_settingsX
* > ├── code
* > │ ├── 0_gather_data.sh
* > │ ├── 1_preprocessing.sh
* > │ ├── 2_genome_assembly.sh
* > │ └── 3_structural_annotation.sh
* > └── data
* > ├── metadata
* > │ └── sample_information.csv
* > ├── raw_data
* > │ ├── SRR000002.fastq.gz
* > │ └── SRR00001.fastq.gz
* > └── trimmed_data
* > ├── SRR00001.trimmed.fastq.gz
* > └── SRR00002.trimmed.fastq.gz




#### Metadata

The spreadsheet with the metadata can be found [here](https://docs.google.com/spreadsheets/d/14asmAz9bGY2Ze3TRD-lEXLUNAKdh2trXhlxMIGghjeU/edit?usp=sharing).


***


## Methods

QC - Trim - QC


Assembly & QC


Binning & QC

***

## Daily Log

|Date|Activity|
|--------|--------|
|    2021-03-26    |    Seminar - introduction to project and to paper. Creation of GitHub repository. Created wiki for project. Wrote basic version of Project Plan.    |
|    2021-04-15    |    Extensive updates to Project Plan and Project Wiki. Individual progress meeting with Dasha.    |


***

## To Do (Notes to Myself)

- [x] Write Project Plan
- [ ] Write Data Management Plan
- [ ] Write info about data in wiki (metadata etc, see student manual for details)
- [ ] Check-in meeting with Dasha 2021-04-15 at 15:45.
- [ ] Go through paper again
- [ ] For "fun" make project flow diagram
- [ ] Add goals / Hypotheses to project plan
- [ ] Create Metadata spreadsheet
- [ ] At the very end, divide wiki into pages.