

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
## Directory Structure
![image](https://github.com/user-attachments/assets/e5985bb3-74ed-49d4-892d-0f8fd7fe3038)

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
## Future Directions

- Consider **metaproteomics** or **cultivation** methods for validation of metabolic functions.  
- Perform **seasonal or longitudinal sampling** to track dynamic microbial responses.

---

## Acknowledgments

Thanks to the **UPPMAX computing facility** for resources and support.  
Raw sequencing data was sourced from the **NIH Sequence Read Archive (SRA)**.


 The best TA- Lorenzo.
