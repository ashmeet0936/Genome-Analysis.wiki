

## Overview

The main aim of the project is to analyze the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico (nGOM) dead zone by integrating metagenomic and metatranscriptomic data from two contrasting sites—**hypoxic** and **oxic**.  
I try to show how microbial communities adapt and contribute to **biogeochemical cycles** under low-oxygen conditions.

- **Input Data**: Raw metagenomic and metatranscriptomic reads from the Sequence Read Archive (SRA)  
- **Output Data**: Assembled genomes, binned genomes, annotated genes, gene expression levels, and differential expression results

### Biological Source

- **Environment**: Northern Gulf of Mexico (nGOM) hypoxic coastal zone  
- **Sample Type**: Seawater (10 L), filtered through 2.7 µm prefilter and 0.22 µm Sterivex filter  
- **Preservation**: Filters stored in RNAlater at −20°C  
- **Sampling Sites**:
  - Six stations: D1, D2, D3, E2, E2A, and E4
  - Represent both hypoxic and oxic water layers
  - Collected from near-bottom waters (depths of 8–30 m)

---

## Data Processing

### Quality Control  
I used **FastQC** (available on UPPMAX) to assess raw reads for quality, adapter content, and sequence duplication.  

### Preprocessing  
**Trimmomatic** was used to trim adapters and low-quality regions, improving read quality for downstream analysis.  

### Assembly  
**MEGAHIT** assembled the trimmed reads into contigs, optimized for large metagenomic datasets.  
**QUAST** evaluated assembly metrics (e.g., N50, total length).

### Binning  
**MetaBAT** grouped contigs into draft genomes using tetranucleotide frequencies and coverage profiles.

### Phylogenetic Classification  
**GTDB-Tk** assigned taxonomy to bins to identify evolutionary relationships.

### Quality Assessment  
**CheckM** assessed bin completeness and contamination to ensure reliability.

### Annotation  
**Prokka** predicted genes and functions in each bin.  
**eggNOG-mapper** (optional) was used for deeper functional annotation, KEGG pathway mapping, and ortholog detection.

### Expression Analysis  
Mapped metatranscriptomic reads to assembled genomes using **BWA**.  
Then gene counts were generated using **HTSeq** for expression quantification.

---

## Data Cleaning

After retrieving raw data from SRA, I grouped the samples into **hypoxic** and **oxic** based on oxygen metadata for proper categorization.

---

## Estimation of Time needed for each step

| Step                                         | Estimated Time                  |
|---------------------------------------------|---------------------------------|
| Quality Control + Trimming (Preprocessing)  | ~15 minutes                     |
| Assembly (MEGAHIT + QUAST)                  | ~6 hours (critical checkpoint)  |
| Binning (MetaBAT)                           | ~30 minutes                     |
| Quality Assessment (CheckM)                 | 45 minutes – 2 hours            |
| Phylogenetic Analysis (GTDB-Tk)             | ~45 minutes                     |
| Annotation (Prokka + optional eggNOG-mapper)| ~1 hour                         |
| Expression Analysis (BWA + HTSeq)           | Variable, depending on data     |

---

### Data Quality and Preprocessing

- **FastQC** detected minor adapter contamination and quality drop-off at ends.  
- **Trimmomatic** removed low-quality reads and adapters.  
- Post-trimming **FastQC** confirmed improvements.

### Assembly and Binning

- **MEGAHIT** produced high-quality assemblies with good N50 values.  
- **MetaBAT** recovered representative genome bins for dominant taxa.  
- **CheckM** results:  
  - Completeness > 90%  
  - Contamination < 5%

### Phylogenetic Analysis

- **GTDB-Tk** assigned bins to expected microbial taxa in line with known Gulf of Mexico communities.

### Gene Annotation and Functional Insights

- **Prokka** annotated genes linked to **nitrogen and sulfur cycling**.  
- **eggNOG-mapper** revealed enriched **KEGG pathways** in hypoxic bins related to:
  - Anaerobic respiration  
  - Oxidative stress response  

### Expression Analysis

- Metatranscriptomic reads were successfully mapped using **BWA**.  
- **HTSeq** quantified gene expression:
  - Upregulation of genes related to **denitrification**, **sulfate reduction**, and **alternative electron acceptors** in **hypoxic** zones.

---

## Bin Quality Summary

| Site | Bin ID         | Completeness (%) | Contamination (%) |
|------|----------------|------------------|--------------------|
| D1   | D1_binning.24  | 96.58            | 2.99               |
| D1   | D1_binning.2   | 93.16            | 4.13               |
| D1   | D1_binning.4   | 89.14            | 3.08               |
| D1   | D1_binning.14  | 85.96            | 1.58               |
| D3   | D3_binning.32  | 97.63            | 0.10               |
| D3   | D3_binning.18  | 96.21            | 1.10               |
| D3   | D3_binning.10  | 94.77            | 3.42               |
| D3   | D3_binning.21  | 94.41            | 0.00               |

---

## Future Directions

- Consider **metaproteomics** or **cultivation** methods for validation of metabolic functions.  
- Perform **seasonal or longitudinal sampling** to track dynamic microbial responses.

---

## Acknowledgments

Thanks to the **UPPMAX computing facility** for resources and support.  
Raw sequencing data was sourced from the **NIH Sequence Read Archive (SRA)**.


 The best TA- Lorenzo.
