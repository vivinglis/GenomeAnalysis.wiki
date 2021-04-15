# GenomeAnalysis Wiki

This wiki contains the following:
* Project Plan: outlines the project, including timeline, goals, etc.
* Data Management Plan: a plan for how to structure and store data and metadata.
* Methods: description of the analyses performed and their results, including biological interpretations.
* Daily Log: a general description of what I did and when.


Remember to include in the wiki:

> * A section for each analysis you run (quality control, assembly, RNA mapping, etc) with explanations on methods you are using, the results you got, a short discussion about them, etc
> * Any general thoughts, discussions, speculation, etc that you may have about the project and your overall results
> * BIOLOGICAL INTERPRETATIONS OF RESULTS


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