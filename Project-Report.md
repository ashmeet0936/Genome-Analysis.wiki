

# Overview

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
# Comparing Microbial Communities in Oxic (D1) and Hypoxic (D3) Environments

I analyzed metagenomic samples from two environments in the Gulf of Mexico:

- **D1 (Oxic)**: An area with oxygen present.
- **D3 (Hypoxic)**: A zone with very low or no oxygen.

Why compare these? Because the amount of oxygen in an environment shapes the types of microbes living there. Aerobic microbes (which need oxygen) dominate in oxic zones, while anaerobic ones (which don’t) thrive in hypoxic zones. By comparing DNA assemblies from both environments, we can learn how microbial communities differ in structure and function.

---

## Assembly Stats: How Good Are the Assemblies?

| Metric            | D1 (Oxic)  | D3 (Hypoxic) |
|-------------------|------------|--------------|
| Total contigs     | 201,149    | 178,662      |
| Total length      | 255.9 Mbp  | 243.1 Mbp    |
| N50               | 1,496 bp   | 1,659 bp     |
| Largest contig    | 150,282 bp | 343,433 bp   |
| Contigs ≥ 5 kbp   | 5,432      | 5,306        |
| GC content        | 47.39%     | 48.64%       |

### What Does This Tell Us?

- **Contigs** are pieces of DNA assembled from reads. Fewer contigs and a larger *N50* (like in D3) means the assembly is less fragmented and more complete.
- **D3 has a huge contig (343kbp)**, which is great—long contigs are more informative.
- **GC content** is slightly higher in D3, hinting that the microbes there may have different evolutionary traits.

**meaning** The hypoxic environment (D3) produced a better-quality assembly in thi case.

---

## Bins and Mapping: Are the Assemblies Useful?

Then binning of the assemblies was done to group together contigs from the same organism, and then we checked how many reads from the sample actually matched these bins.

### What Did We See?

- D3 bins had **higher read coverage**—especially `D3_bin10` and `D3_bin18`, which had a ton of reads mapped to them.
- D1 bins had fewer reads and seemed more fragmented, making it harder to assign reads confidently.

---

## What Kinds of Microbes Are These?

I used **GTDB-Tk** to classify the bins taxonomically.

![MAGs per Phylum](https://github.com/user-attachments/assets/5c58b806-9c05-45ee-ad9c-7e86ac928605)

### Key Findings

- Many bins from D1 belonged to **Actinomycetota**, a phylum known for soil bacteria and antibiotic production.
- Bins from both D1 and D3 belonged to **Planctomycetota**, a phylum with some very unique cell biology.
- Some bins (especially from D3) couldn’t be matched well to known microbes. These may be **new or less studied organisms**!

**Why this matters**: Hypoxic zones might harbor more novel microbes, potentially due to the challenging conditions that select for unusual adaptations.

---

## How Similar Are These Genomes to Known Ones?

Then I, compared our bins to reference genomes using **ANI (Average Nucleotide Identity)** and **MSA (Multiple Sequence Alignment percent)**.

![ANI vs. MSA](https://github.com/user-attachments/assets/693efb4d-0f1f-4401-8352-3b6e1d2f8198)

### What We Learned

- **High ANI and MSA** = close relatives to known microbes (e.g., `D1_bin2`, `D1_bin24`).
- **Low MSA** but decent ANI = possible **novel strains** (e.g., `D3_bin10`, `D3_bin18`).

This suggests that D3 might contain microbes we haven’t seen much of before—cool for discovering new biology!

---

## RED Values: How "New" Are These Microbes?

RED stands for **Relative Evolutionary Divergence**. Higher RED = more recently evolved organisms.

![RED Values](https://github.com/user-attachments/assets/88f84bfc-8e6b-4577-b610-5dcbf963d009)

###  Findings

- `D1_bin14` (Actinomycetota) had the **highest RED** (~0.98), indicating it's a pretty new branch on the tree of life.
- Bins from **Nitrospinota, Marinisomatota, Pseudomonadota** (mainly D3) also showed **moderate-to-high RED**, hinting at interesting diversity.

---

## What Functions Do These Microbes Have?

I ran **Prokka** to find protein-coding genes, tRNAs, and rRNAs.

![Functional Annotation](https://github.com/user-attachments/assets/27a634f9-622b-4cd6-85f7-87dcced82af3)

### Main Observations

- **More CDS (coding sequences)** in `D1_bin4` and `D3_bin32`—these might be larger genomes.
- **More tRNAs** in D3 bins, suggesting they can make more types of proteins.
- **Few rRNAs**, which is common since they’re hard to assemble.

 **Why care?** Functional genes tell us what these microbes might be doing—like metabolizing oxygen, fixing nitrogen, or surviving in harsh environments.

---

## Which Genes Are Most Abundant?

Then I counted which genes had the most reads in each environment.

### Important Genes in D1 (Oxic)

| Gene  | Reads |
|-------|-------|
| atpB, pth, guaB, argG, guaA, truB, truA, hisD, metK, pyrG | 9619 each |

These are **core metabolism genes**—needed for ATP synthesis, amino acid biosynthesis, etc. Makes sense for a high-oxygen environment with active microbes!

![Top Genes Oxic](https://github.com/user-attachments/assets/9b713abd-b163-46f5-b4e7-97fb0462d6b1)

---

### Important Genes in D3 (Hypoxic)

| Gene | Reads |
|------|-------|
| argG, metK, pyrG, pth, btuD_1, btuD_2, hisD, guaA, miaB, atpB | 13957 each |

Still see core genes here, but now also:
- **btuD**: Involved in vitamin B12 transport (needed more in anaerobic conditions).
- **miaB**: Related to tRNA modification—may help translation under stress.

![Top Genes Hypoxic](https://github.com/user-attachments/assets/9669fc1a-51da-4a53-a6c4-6b299cc68093)

 **Takeaway**: Even though many essential genes are shared, some are more prominent in hypoxic conditions—hinting at adaptation to low oxygen.

---


### Summmary

- The **hypoxic (D3)** environment gave us **better genome assemblies**.
- D3 also showed signs of **higher novelty**—microbes that are less studied or even new.
- We also found **functional differences** between microbes from oxic and hypoxic zones.
- Some genes, especially those linked to survival in low oxygen, are more abundant in D3.

### Things to Keep in Mind

- Even the best assemblies can have errors—some microbes may still be under-represented.
- Using long-read sequencing in future could give even better results.

---

## Future Directions

- Consider **metaproteomics** or **cultivation** methods for validation of metabolic functions.  
- Perform **seasonal or longitudinal sampling** to track dynamic microbial responses.

---

## Acknowledgments

Thanks to the **UPPMAX computing facility** for resources and support.  
Raw sequencing data was sourced from the **NIH Sequence Read Archive (SRA)**.
The best TA- Lorenzo.
