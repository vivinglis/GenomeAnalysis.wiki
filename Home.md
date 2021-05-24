# Welcome to the GenomeAnalysis Wiki!

This wiki contains the following:
* [Project Plan](https://github.com/vivinglis/GenomeAnalysis/wiki/1.-Project-Plan): outlines the project, including timeline, goals, etc.
* [Data Management Plan](https://github.com/vivinglis/GenomeAnalysis/wiki/2.-Data-Management-Plan): a plan for how to structure and store data and metadata.
* Analysis: including description of methods, analysis of results and biological interpretation, as well as general reflections and answers to questions from the Student Manual.
   * [Preprocessing](https://github.com/vivinglis/GenomeAnalysis/wiki/3.-Preprocessing): QC of raw reads - trimming - QC of trimmed reads, answers to questions on "Reads quality control" and "Reads preprocessing".
   * [Assembly](https://github.com/vivinglis/GenomeAnalysis/wiki/4.-Assembly):
   * [Binning](https://github.com/vivinglis/GenomeAnalysis/wiki/5.-Binning)
   * [Annotation](https://github.com/vivinglis/GenomeAnalysis/wiki/6.-Annotation)
   * [RNA Mapping]
   * Phylogenetic Placement
   * Extra Analyses
* [Daily Log](https://github.com/vivinglis/GenomeAnalysis/wiki#daily-log): a general description of what I did and when.


## General Reflections

- I wasn't able to keep up with the deadlines due to illness. This severely impacted my ability to do everything I wanted to in this project.
- I know that stuff takes longer than you think it does, but that is more true than I realised. Running software is one thing, but debugging and reading up about various software (and associated options) is what really takes time. I also fell down a few rabbit holes (for example getting way to into CheckM) when I should have been doing other stuff.
- Open source tools are great, but the quality of the documentation really varies. Some are straightforward and understandable (prokka, FastQC), while others are a nightmare (PhyloPhlAn).

***

## Daily Log

|Date|Activity|
|--------|--------|
|    2021-03-26    |    Seminar - introduction to project and to paper. Creation of GitHub repository. Created wiki for project. Wrote basic version of Project Plan.    |
|    2021-04-15    |    Extensive updates to Project Plan and Project Wiki. Individual progress meeting with Dasha.    |
|    2021-04-20    |    Copied repository locally on UPPMAX and on laptop. Created folder structure according to data management plan. Soft links to data, general preprocessing which included running fastQC on RNA raw reads and fastQC on trimmed DNA reads. Wrote scripts for trimming RNA reads and for DNA assembly.|
|    2021-04-21    |    After some minor issues, trimmed RNA reads (went suspiciously quickly), ran fastqc on trimmed RNA reads, began DNA assembly - gave it 20 hours to run. DNA assembly completed after 4 hours, likely due to additional kmer parameters. Submitted script to run metaquast.py on the metagenomic assemblies for sites D1 and D3.    |
|    2021-05-03    |    Checked output from metaquast. Wrote script to run metabat and submitted batch job. Read up on CheckM so that I could run it. Metabat finished running and gave 12 bins for D1 and 21 bins for D3.     |
|    2021-05-04    |    Fell down a CheckM rabbit hole. Wrote script to run CheckM, wrote draft script to run prokka. Ran first round of CheckM. Will now attempt to modify the bins to remove contamination. Check-in meeting with Dasha - asked questions about extra analyses and listed what I had left to do.    |
|    2021-05-23    |    Decided to save extra modification of bins for "extra analyses" and continue with annotation. Ran prokka on both sites (D1 and D3).    |

***

## To Do (Notes to Myself)
- [ ] Make Data Management Plan prettier
- [ ] Edit metadata spreadsheet
- [ ] Put metadata spreadsheet in repository
- [ ] Write info about data in wiki (metadata etc, see student manual for details)
- [ ] Go through paper again
- [ ] For "fun" make project flow diagram
- [ ] Add goals / Hypotheses to project plan
- [ ] Make preprocessing script nice and neat - add versions of software, and load modules
***
