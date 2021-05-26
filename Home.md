# Welcome to the GenomeAnalysis Wiki!

This wiki contains the following:
* [Project Plan](https://github.com/vivinglis/GenomeAnalysis/wiki/1.-Project-Plan): outlines the project, including timeline, goals, etc.
* [Data Management Plan](https://github.com/vivinglis/GenomeAnalysis/wiki/2.-Data-Management-Plan): a plan for how to structure and store data and metadata.
* Analysis: including description of methods, analysis of results and biological interpretation, as well as general reflections and answers to questions from the Student Manual.
   * [Preprocessing](https://github.com/vivinglis/GenomeAnalysis/wiki/3.-Preprocessing): QC of raw reads - trimming - QC of trimmed reads, answers to questions on "Reads quality control" and "Reads preprocessing".
   * [Assembly](https://github.com/vivinglis/GenomeAnalysis/wiki/4.-Assembly): Assembly and QC of assembly, answers to questions on "Genome and Metagenome Assembly" and "Assembly evaluation".
   * [Binning](https://github.com/vivinglis/GenomeAnalysis/wiki/5.-Binning): Binning of assembled contigs and QC of bins, answers to questions on "Binning" and "Binning evaluation".
   * [Annotation](https://github.com/vivinglis/GenomeAnalysis/wiki/6.-Annotation): Annotation of bins, answers to questions on "Annotation". 
   * [RNA Mapping](https://github.com/vivinglis/GenomeAnalysis/wiki/7.--RNA-Mapping): Alignment of RNA reads to bins, processed files, read counting, answers to questions on "Mapping", "Post-mapping analyses" and "Read counting".
   * [Phylogenetic Placement](https://github.com/vivinglis/GenomeAnalysis/wiki/8.-Phylogenetic-Placement): Assignment of taxonomic IDs to bins and answers to questions on "Phylogenetic placement".
   * [Extra Analyses](https://github.com/vivinglis/GenomeAnalysis/wiki/9.-Extra-Analyses): Description of a few extra analyses that I would have run if I had the time.
* [Daily Log](https://github.com/vivinglis/GenomeAnalysis/wiki#daily-log): a general description of what I did and when, mostly so that I could keep track myself. This was very useful - especially when getting error messages from UPPMAX and not seeing them until a week later. The daily log allowed me to go back and identify what I ran that day.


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
|    2021-05-23    |    Decided to save extra modification of bins for "extra analyses" and continue with annotation. Ran prokka on all bins at both sites (D1 and D3).    |
|    2021-05-24    |    Struggled with latest version of phylophlan before finally giving up and running 0.99 instead. Extensive updates to wiki (including answers to student manual questions). Realised that I should probably ditch a couple bins because the quality is so poor.   |
|    2021-05-25    |    ~~_Started my day by vomiting!_~~ Finally figured out how to run phylophlan 0.99, submitted as batch job to slurm. Mapped RNA reads against concatenated reference fasta of all bins at a site (based on the paper's methods) with bwa. Spent hours trying to run HTseq on the .bam files but kept getting an error saying it couldn't recognise the input file. Extensive updates to wiki and started on my presentation slides.   |
|    2021-05-26    |    Checked output of phylophlan. Finished writing up GitHub wiki. Finished slides and handed them in.   |