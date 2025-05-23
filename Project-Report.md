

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
# Workflow Steps

## 1. Read QC & Trimming

### Purpose
To ensure raw sequencing reads are of high quality for downstream analysis by removing low-quality reads, adapters, and sequencing artifacts.

### Key Steps
- **Quality Assessment**
  - Use **FastQC** to evaluate per-base sequence quality, GC content, and adapter content.
- **Trimming and Filtering**
  - Use **Trimmomatic** or **fastp** to:
    - Remove bases with Phred score < 20 or 30
    - Remove adapters and non-biological sequences
    - Ensure paired-end reads remain in sync

### Why It’s Important
Improves data accuracy and ensures reliable downstream analysis by eliminating noise.

---

## 2. Assembly

### Purpose
To reconstruct the original genome from short sequencing reads by assembling them into longer contigs.

### Key Steps
- **De Bruijn Graph Assembly**
  - Use **MEGAHIT** to assemble reads using k-mer-based graph algorithms.
- **Parameter Choices**
  - **K-mer Range**: 21–121 to capture various overlap lengths
  - **Minimum Contig Length**: Typically 200 bp to remove short, likely non-informative contigs

### Why It’s Important
Accurate assembly is essential for identifying genes, metabolic functions, and supports high-quality binning and annotation.

---

## 3. Binning

### Purpose
To group contigs into genome bins that ideally represent individual microbial species or strains.

### Selected High-Quality Bins (Completeness ≥85%, Contamination ≤5.5%)

| Site | Bin ID         | Completeness (%) | Contamination (%) |
| ---- | -------------- | ---------------- | ----------------- |
| D1   | D1_binning.24  | 96.58            | 2.99              |
| D1   | D1_binning.2   | 93.16            | 4.13              |
| D1   | D1_binning.4   | 89.14            | 3.08              |
| D1   | D1_binning.14  | 85.96            | 1.58              |
| D3   | D3_binning.32  | 97.63            | 0.10              |
| D3   | D3_binning.18  | 96.21            | 1.10              |
| D3   | D3_binning.10  | 94.77            | 3.42              |
| D3   | D3_binning.21  | 94.41            | 0.00              |

I got 8 high-quality bins total (4 from D1, 4 from D3) according to my chosen thresholds!

### Key Steps
- **Metagenomic Binning**: Use **MetaBAT2** based on tetranucleotide frequencies and differential coverage.
- **Clustering**: Contigs are grouped by coverage profiles and sequence composition.

### Why It’s Important
Binning helps reconstruct Metagenome-Assembled Genomes (MAGs), key to studying microbial ecology.

---

## 4. Quality Control of Bins

### Purpose
To assess genome bin quality to ensure high completeness and low contamination.

### Key Steps
- **CheckM Analysis**: Uses single-copy marker genes to estimate:
  - **Completeness**
  - **Contamination**

### Why It’s Important
Ensures only reliable bins are used for annotation and downstream analysis.

---

## 5. Phylogenetic Classification

### Purpose
To determine the taxonomic identity of genome bins for ecological interpretation.

### Key Steps
- **GTDB-Tk Classification**:
  - `classify_wf`: Assigns taxonomic labels using marker genes
  - `de_novo_wf`: Constructs phylogenetic trees to infer evolutionary relationships

### Why It’s Important
Connects metabolic functions to microbial lineages and compares microbial communities across environments.

---

## 6. Genome Annotation

### Purpose
To predict genes and annotate functions, revealing the metabolic potential of each genome.

### Key Steps
- **Gene Prediction**: Use **Prokka** to identify:
  - Protein-coding genes
  - rRNAs and tRNAs
  - Functional annotations (UniProt, KEGG)
- **Functional Annotation**:
  - Optionally use **eggNOG-mapper** for deeper KEGG pathway and orthology analysis

### Why It’s Important
Helps identify roles in nutrient cycling, anaerobic metabolism, and environmental adaptation.

---

## 7. Read Mapping & DNA Coverage Estimation
### Purpose
To estimate the relative abundance of each bin by mapping DNA reads back to the assembled genomes.

### Steps:
- **Read Alignment**: Use **BWA** to align DNA reads to bins, producing BAM files.
- **Coverage Calculation**: Use **samtools** to calculate:
  - Per-bin coverage
  - Relative abundance across samples
- **Disk Optimization**: Intermediate BAMs can be discarded after coverage is extracted.

### Why It’s Important
Provides insights into which genomes are more abundant in different samples or conditions.

---

## 8. Gene Expression Analysis (RNA-level)
### Purpose:
To determine which genes are actively expressed under oxic and hypoxic conditions using RNA-seq data.

### Key Steps
- **Read Mapping for RNA**: Used **BWA** to align trimmed RNA-seq reads to Prokka-annotated gene files.
- **Gene Count Calculation**: Used **HTSeq-count** to generate read counts for each predicted gene. This provides gene-level expression values.
- **Normalization & Interpretation**: Compare gene expression between conditions (oxic vs hypoxic) to identify differentially active pathways and stress responses.

### Why It’s Important
Unlike DNA coverage, which reflects potential presence, RNA expression shows active biological processes and how microbes respond to environmental changes in real time.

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
