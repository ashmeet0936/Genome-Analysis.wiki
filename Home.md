**Welcome to the Genome-Analysis wiki!**


## Project Overview
The aim of this project is to analyze the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico "dead zone" using metagenomic and metatranscriptomic data. This dead zone refers to low oxygen, which is caused by nutrient runoff, like nitrogen from fertilizers, which leads to blooms of algae. When these algae break down, they use up the oxygen in the water. Previous researchers have shown that different bacterial groups inhabit these regions, but very little is known about their metabolic roles in the ecosystem. 
The study aims to understand how these lesser-known microbial groups contribute to the movement of substances in the environment during these low-oxygen periods.

**Project Planning Questions**

>What is input and output data?

Input: Raw metagenomic and meta-transcriptomic reads from the Sequence Read Archive (SRA).

Output: Assembled genomes, binned genomes, annotated genes, expression levels, and differential expression results.

### Data Processing
1. **Quality Control**: Use FastQC to assess the quality of raw reads and identify any issues such as low-quality regions or adapters. 
-This step ensures that the data is free from errors and artifacts that could affect downstream analyses.
2. **Preprocessing**: Trim adapters and low-quality bases from reads using Trimmomatic to ensure high-quality data for downstream analyses.
-Trimming improves data accuracy and reduces noise in the dataset
3. **Assembly**: Assemble the trimmed reads into contigs using MEGAHIT, which is designed for large and complex metagenomic datasets. #quality quest
-Assembly reconstructs the genomic sequences from short reads, providing a foundation for further analysis 
4. **Binning**: Classify the assembled contigs into draft genomes using MetaBAT, which leverages tetranucleotide frequency and coverage information.
-Binning allows us to separate contigs into individual genomes, enabling the study of specific microbial taxa
5. **Phylogenetic Analysis**: Gtdb-tk will be used.
-To classify the binned genomes and understand their evolutionary relationships
6. **Quality Assessment**: Evaluate the completeness and contamination of each bin using CheckM to ensure the reliability of the assembled genomes.
-Quality assessment ensures that the bins are accurate and representative of individual genomes.
7. **Annotation**: Predict genes and their functions in each bin using Prokka, which combines structural and functional annotation.
-Annotation identifies genes and their potential functions, providing insights into microbial metabolism.
8. **Expression Analysis**: Map RNA reads to the assembled genomes using BWA and quantify gene expression levels using HTSeq.
-Expression analysis reveals which genes are actively transcribed, indicating metabolic activity under different conditions.

### Data cleaning
I went through the data which was retrieved from NIH using the accession codes and then I classified (named) the data into hypoxic and oxic based on the sites and oxygen concentration to make it look more clean.



# Methods

## Reads Preprocessing: Trimming + Quality Check (Before and After)

## Quality Check

**FastQC:**
Purpose: Assess the quality of raw sequencing reads to identify issues such as low-quality regions, adapters, and sequencing errors.

**Steps: **

Download and install FastQC.

Run FastQC on all raw FASTQ files:

`fastqc raw_*.fastq.gz -o fastqc_raw/`

**Trimming:**
* Trimmomatic:

Purpose: Remove adapters and low-quality bases from reads to improve assembly accuracy.

**Steps:**

* Download and install Trimmomatic.
* Run Trimmomatic on raw reads:

**Post-Trimming Quality Check:**

**FastQC:**

* Run FastQC on trimmed reads to ensure quality improvement:

`fastqc trimmed_*.fastq.gz -o fastqc_trimmed/`

## Metagenome Assembly

**MEGAHIT:**


Purpose: Assemble trimmed reads into contigs using an efficient algorithm for large and complex metagenomic datasets.
**Steps:**
* Download and install MEGAHIT.
* Run MEGAHIT on trimmed reads:

## Project Plan
- **Timeline**:
  - **Preprocessing**: 15 minutes to assess and trim reads.
  - **Assembly**: 6 hours (major checkpoint) to generate contigs from the metagenomic data. 
  - **Binning**: 30 minutes to classify contigs into genomes.
  - **QC**: 45 minutes to 2 hours to evaluate the quality of bins.
  - **Phylogeny**: 45 minutes to construct phylogenetic trees.
  - **Annotation**: 1 hour to predict genes and their functions.
  - **Expression**: Variable time based on the number of samples and genes analyzed.
- **Checkpoints**: Assembly completion is the critical checkpoint before proceeding to binning and expression analysis.

## Conclusion
This study provides a comprehensive analysis of the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico dead zone. By following this structured approach, I aim to replicate and extend the findings of the original study, hopefully offering new insights into the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico dead zone. This work will be documented and shared via GitHub Wiki for transparency and reproducibility, making sure that the methods and results are accessible to the scientific community and future researchers.
