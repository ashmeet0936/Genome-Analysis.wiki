**Welcome to the Genome-Analysis wiki!**



**Project Planning Questions**

>What software would you use?

* FastQC: For quality control of raw reads.
* Trimmomatic: For trimming adapters and low-quality bases from reads.
* MEGAHIT: For metagenome assembly.
* MetaBAT: For binning assembled contigs into genomes.
* CheckM: For evaluating the quality of bins (completeness and contamination).
* Prokka: For functional annotation of assembled genomes.
* BWA: For mapping RNA reads to assembled genomes.
* HTSeq: For counting reads mapped to genomic features.
* DESeq2: For differential expression analysis.

>In what order?

* Data Familiarization: Understand the data type (metagenomic and metatranscriptomic) and source.
* Reads Quality Control: Use FastQC to assess read quality.
* Reads Preprocessing: Trim adapters and low-quality reads using Trimmomatic.
* Metagenome Assembly: Assemble reads using MEGAHIT.
* Binning: Classify contigs into genomes using MetaBAT.
* Binning Evaluation: Assess bin quality using CheckM.
* Functional Annotation: Annotate genes using Prokka.
* Expression Analysis: Map RNA reads using BWA and count reads using HTSeq.
* Differential Expression: Analyze expression data with DESeq2.



>What is input and output data?

Input: Raw metagenomic and metatranscriptomic reads from the Sequence Read Archive (SRA).

Output: Assembled genomes, binned genomes, annotated genes, expression levels, and differential expression results.

>What happens in each step?

* Data Familiarization: Gather metadata and understand the experimental design.
* Reads Quality Control: Check for low-quality regions and adapters in reads.
* Reads Preprocessing: Trim low-quality regions and adapters from reads.
* Metagenome Assembly: Assemble trimmed reads into contigs.
* Binning: Group contigs into draft genomes based on sequence composition and coverage.
* Binning Evaluation: Estimate completeness and contamination of each bin.
* Functional Annotation: Predict genes and their functions in each bin.
* Expression Analysis: Map RNA reads to assembled genomes and count reads per gene.
* Differential Expression: Identify genes with significantly different expression levels across conditions.


# Genome Analysis Project Report

## Project Overview
The aim of this project is to analyze the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico "dead zone" using metagenomic and metatranscriptomic data. This dead zone refers to low oxygen, which is caused by nutrient runoff, like nitrogen from fertilizers, which leads to blooms of algae. When these algae break down, they use up the oxygen in the water. 
The study aims to understand how these lesser-known microbial groups contribute to the movement of substances in the environment during these low-oxygen periods.

## Research Questions
- What are the metabolic contributions of specific uncultivated lineages (e.g., Marine Group II Euryarchaeota, SAR406, SAR202) during hypoxia?
- How do these organisms contribute to biogeochemical processes such as carbon and nitrogen cycling in low oxygen environments?

## Methods

### Data Familiarization
- **Data Type**: Metagenomic and metatranscriptomic reads from the Northern Gulf of Mexico.
- **Sequencing Technology**: Illumina HiSeq 2000 for short-read data and Nanopore for long-read data.
- **Sample Collection**: Seawater samples from hypoxic and oxic conditions, collected and preserved using standardized protocols.

### Data Processing
1. **Quality Control**: Use FastQC to assess the quality of raw reads and identify any issues such as low-quality regions or adapters.
2. **Preprocessing**: Trim adapters and low-quality bases from reads using Trimmomatic to ensure high-quality data for downstream analyses.
3. **Assembly**: Assemble the trimmed reads into contigs using MEGAHIT, which is designed for large and complex metagenomic datasets.
4. **Binning**: Classify the assembled contigs into draft genomes using MetaBAT, which leverages tetranucleotide frequency and coverage information.
5. **Quality Assessment**: Evaluate the completeness and contamination of each bin using CheckM to ensure the reliability of the assembled genomes.
6. **Annotation**: Predict genes and their functions in each bin using Prokka, which combines structural and functional annotation.
7. **Expression Analysis**: Map RNA reads to the assembled genomes using BWA and quantify gene expression levels using HTSeq.
8. **Differential Expression**: Identify differentially expressed genes across conditions using DESeq2 to understand metabolic activity.

## Data Handling and Storage
- **Raw Data**: Original FASTQ files from the Sequence Read Archive (SRA).
- **Trimmed Data**: Processed reads after quality control and trimming.
- **Assembly**: Contigs generated from metagenome assembly.
- **Binning**: Binned genomes and associated quality metrics.
- **Annotation**: Functional annotations and metabolic pathway files.
- **Expression Data**: RNA mapping files and expression quantification results.
- **Results**: Summarized findings, including visualizations and tables.
- **Scripts**: All analysis scripts and commands for reproducibility, stored in a dedicated folder.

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

## Expected Results
- Identification of key metabolic pathways and active taxa in hypoxic conditions.
- Insights into how specific microbial lineages contribute to biogeochemical processes in the Northern Gulf of Mexico dead zone.
- Comparative analysis of metabolic activity between hypoxic and oxic conditions.

## Resources and Support
- **Software Documentation**: I will refer to official documentation for tools like FastQC, Trimmomatic, MEGAHIT, MetaBAT, CheckM, Prokka, BWA, HTSeq, and DESeq2.
- **Online Communities**: I will utilize forums such as Stack Overflow and BioStars for troubleshooting and seeking advice.
- **University Resources**: The course workshops and training sessions on bioinformatics tools and techniques.
- **Teachers**: Available via email, during lab sessions, or through Studium for guidance and support.

## Metadata
Metadata includes detailed information about sample collection, sequencing parameters, and environmental conditions. This information is crucial for understanding the context of the data and can be found in the Sequence Read Archive (SRA) and the original study. It helps in interpreting the biological significance of the findings.

## Discussion
Through this project, it will provide valuable insights into microbial metabolism in hypoxic zones, contributing to a broader understanding of biogeochemical processes in these environments. Challenges may include handling large datasets and interpreting complex metabolic pathways, but these can be solved through careful planning, the use of robust bioinformatics tools, and collaboration with peers and instructors.

## Conclusion
By following this structured approach, I aim to replicate and extend the findings of the original study, hopefully offering new insights into the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico dead zone. This work will be documented and shared via GitHub Wiki for transparency and reproducibility, making sure that the methods and results are accessible to the scientific community and future researchers.
