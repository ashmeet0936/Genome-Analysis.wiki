# Workflow Steps

## 1. Read QC & Trimming
### Purpose
To ensure raw sequencing reads are of high quality for downstream analysis by removing low-quality reads, adapters, and sequencing artifacts.

### Key Steps
- **Quality Assessment**  
  Use **FastQC** to evaluate per-base sequence quality, GC content, and adapter content.

- **Trimming and Filtering**  
  Use **Trimmomatic** or **fastp** to:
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
  Use **MEGAHIT** to assemble reads using k-mer-based graph algorithms.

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




| Site | Bin ID          | Completeness (%) | Contamination (%) |
|------|------------------|------------------|--------------------|
| D1   | D1_binning.24    | 96.58            | 2.99               |
| D1   | D1_binning.2     | 93.16            | 4.13               |
| D1   | D1_binning.4     | 89.14            | 3.08               |
| D1   | D1_binning.14    | 85.96            | 1.58               |
| D3   | D3_binning.32    | 97.63            | 0.10               |
| D3   | D3_binning.18    | 96.21            | 1.10               |
| D3   | D3_binning.10    | 94.77            | 3.42               |
| D3   | D3_binning.21    | 94.41            | 0.00               |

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

## 7. Read Mapping & Coverage Estimation
### Purpose
To validate bin accuracy and estimate relative abundance by mapping reads back to assembled genomes.

### Key Steps
- **Read Alignment**: Use **BWA** to align reads to bins, producing BAM files.  
- **Coverage Calculation**: Use **samtools** to calculate:  
  - Per-bin coverage  
  - Relative abundance across samples  
- **Disk Optimization**: Intermediate BAMs can be discarded after coverage is extracted.

### Why It’s Important
Confirms bin representativeness and provides abundance estimates essential for comparative analysis.
