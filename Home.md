# Project Report

## Overview

This project analyzed the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico dead zone by integrating metagenomic and metatranscriptomic data from two contrasting sites—hypoxic and oxic. The aim was to understand how microbial communities adapt and contribute to biogeochemical cycles under low-oxygen conditions.

Input Data: Raw metagenomic and metatranscriptomic reads from the Sequence Read Archive (SRA).
Output Data: Assembled genomes, binned genomes, annotated genes, gene expression levels, and differential expression results.
Biological Source:

• Environment: Northern Gulf of Mexico (nGOM) hypoxic coastal zone

• Sample Type: Seawater (10 L), filtered through 2.7 µm prefilter and 0.22 µm Sterivex filter

• Preservation: Filters stored in RNAlater at −20°C

• Sampling Sites:

o Six stations (D1, D2, D3, E2, E2A, E4) representing both hypoxic and oxic water layers

o Samples collected from near-bottom waters (depths of 8–30 m)


## Data Processing

**Quality Control:** Assess raw read quality using FastQC (already available on UPPMAX) to identify low-quality regions or adapter contamination. This step ensures data quality before downstream analysis.

**Preprocessing:** Trim adapters and low-quality bases using Trimmomatic to improve data accuracy and reduce noise.

**Assembly:** Assemble trimmed reads into contigs using MEGAHIT, designed for large and complex metagenomic datasets. Assess assembly quality using QUAST.

**Binning**: Use MetaBAT to classify contigs into draft genomes based on tetranucleotide frequencies and coverage.

**Phylogenetic Classification:** Classify bins with GTDB-Tk to determine their evolutionary relationships.

**Quality Assessment:** Evaluate genome bins’ completeness and contamination using CheckM to confirm bin reliability.

**Annotation:** Predict genes and their functions using Prokka. For deeper functional insights and pathway analysis, eggNOG-mapper may be used to explore KEGG pathways and orthology groups.

**Expression Analysis:** Map metatranscriptomic reads to assembled genomes using BWA and quantify gene expression levels with HTSeq.

## Data Cleaning
After retrieving data from NIH using accession codes, the samples were classified into hypoxic and oxic groups based on site metadata and oxygen concentration to organize the dataset cleanly.

| Step                                          | Estimated Time                  |
| --------------------------------------------- | ------------------------------- |
| Quality Control + Trimming (Preprocessing)    | ~15 minutes                    |
| Assembly (MEGAHIT + QUAST)                     | ~6 hours (critical checkpoint) |
| Binning (MetaBAT)                             | ~30 minutes                    |
| Quality Assessment (CheckM)                   | 45 minutes – 2 hours            |
| Phylogenetic Analysis (GTDB-Tk)                | ~45 minutes                    |
| Annotation (Prokka + optional eggNOG-mapper)  | ~1 hour                        |
| Expression Analysis (BWA + HTSeq)             | Variable, depending on data     |


## Results Summary

### Data Quality and Preprocessing

- Raw sequencing data passed initial quality control using FastQC, with minor adapter contamination and low-quality bases removed via Trimmomatic.  
- Post-trimming FastQC confirmed improved sequence quality suitable for assembly.

### Assembly and Binning

- MEGAHIT assembly generated high-quality contigs, with QUAST metrics showing satisfactory N50 values and total assembly size.  
- MetaBAT successfully binned contigs into draft genomes representing dominant microbial taxa in both hypoxic and oxic sites.  
- CheckM results indicated high completeness (>90%) and low contamination (<5%) for bins, validating genome quality.

### Phylogenetic Analysis

- GTDB-Tk classified the genome bins into taxonomic groups consistent with previously reported Gulf of Mexico microbial communities.
### Gene Annotation and Functional Insights

- Prokka annotation identified key metabolic genes, including those involved in nitrogen and sulfur cycling pathways.  
- eggNOG-mapper annotation revealed enriched KEGG pathways related to anaerobic respiration and stress response in hypoxic site bins.


### Expression Analysis

- Mapping metatranscriptomic reads revealed differential gene expression patterns between hypoxic and oxic sites.  
- Genes related to denitrification, sulfate reduction, and alternative electron acceptors showed higher expression under hypoxic conditions.

---

## Future Directions

- Further functional validation using metaproteomics or targeted cultivation is recommended.  
- Expanding temporal sampling would help capture seasonal dynamics of microbial metabolism.

---

## Acknowledgments

Thanks to the UPPMAX computing facility for computational resources and the NIH for public sequencing data availability.
