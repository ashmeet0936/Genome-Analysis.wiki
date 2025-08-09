# Introduction

The main aim of the paper is to evaluate the metabolic roles of uncultivated bacterioplankton in the Northern Gulf of Mexico dead zone by integrating metagenomic and metatranscriptomic data from two contrasting sites—hypoxic and oxic.
I try to show how microbial communities adapt and contribute to biogeochemical cycles under low-oxygen conditions.

The main steps taken in the analysis by the authors:

-Metagenomic assembly
-Binning
-Phylogenetic analysis
-RNA expression analysis

# QC of DNA and RNA reads

First the data that was acquired I compared it against the metadata on NCBI. I put the DNA and RNA fasta files in seperate folders in my directory and named them with _1 (forward) and _2(reverse) signifying paired strands. I also renamed all the files according to the sites( D1&D3) to which they belonged (oxic or hypoxic) to get a clear understanding between the two different conditions. 
D1 (Oxic): An area with ample oxygen.
D3 (Hypoxic): An area with very low or no oxygen.
The very first step in the analysis is trimming to remove the adapters and noise. To be noted, this was only done for RNA data as DNA data was preprocessed. Then FastQC is used to check the quality. Metrics like coverage and depth were used here. It ensures higher data accuracy and reliable future downstream analysis.

# Genome Assembly and Evaluation

## Assembly
One of the most crucial steps in my analysis was getting an adequate genome assembly. In genome assembly we basically convert short dna reads into longer contigs which represent a genome of single organisms in the sample. Here, i used Megahit as its fast and memory efficient. The algorythm that mgeahit uses a succint De-Brujn graph assembler rather than the tradition De-Brujn graph due to its superior efficiency in memory processing suitable for large metagenomic samples. The k-mers parameter i used was the preset one which is k-21 to k-121 as the idea here it gives the assembler a good balance between sensitivity and specificity. As a small k (like 21) is more sensitive for low coverage but can tangle the graph while, larger k (like 111–121) gives longer, cleaner contigs for abundant genomes but can miss rare ones, hence,using various k values is a good trade‑off. 

I did the assemblies separately for D1 (oxic) and D3 (hypoxic). As the microbes in these two places are very different and have different abundances. I felt if I mix them, the assembler kind of averages things and it can mess up contigs. By doing each site on its own I hoped for cleaner, longer contigs and better bins. It also makes it easier to compare D1 vs D3 later for downstream analysis.

## Evaluation
After getting the assembly, the next step was to evaluate it. I ran QUAST on the separate MEGAHIT assemblies for the oxic (D1) and hypoxic (D3) sites.

<img width="418" height="526" alt="image" src="https://github.com/user-attachments/assets/7a1225db-d1d7-4063-85fa-fff7e61e7e9b" />
<img width="420" height="526" alt="image" src="https://github.com/user-attachments/assets/4c4f3d70-a0c0-4f51-96b8-7866b5f428bd" />



D3 came out less fragmented (178,662 contigs) than D1 (201,149), with a slightly higher N50 (1,659 vs 1,496bp) and a much larger longest contig (343kb vs 150kb). GC content was similar (≈48.6% for D3, 47.4% for D1). Both had 0 ambiguous bases per 100kb. In short, D3 looks more continuous and should bin/map better, while D1 is a bit more fragmented. 

I believe the contiguity and binning patterns make sense biologically too as D3’s hypoxic community seems dominated by a few well‑adapted lineages (cleaner assembly, stronger bins), while D1 assembly reflects a mixed community with more diverse taxa able to live in that environment. 

# Binning 
The next step was to group the assembled genomes into clusters called bins to represent single individual organisms. I binned the two sites independently. Different communities and coverages per site can confuse clustering if mixed, so per‑site binning usually gives cleaner genomes and fewer cross‑sample bins. To achieve this MetaBAT2 groups contigs into bins by looking at two main signals. First is coverage, where the reads are mapped back to the assembly and see how much each contig is covered. Contigs with similar profiling indicate belonging to the same microbe. It's super helpful for telling apart organisms that have similar sequence makeup. Second is sequence composition where MetaBAT2 checks tetranucleotide patterns in each contig. Different microbes tend to have their own fingerprints in these tetra‑mer frequencies, so similar patterns suggest a shared origin. Putting coverage and tetra‑mer fingerprints together lets the tool cluster contigs into bins that represent real organisms in a mixed community. These bins are what we use for further downstream analysis.

After getting the bins, I used CheckM to evaluate them. 

<img width="1578" height="643" alt="image" src="https://github.com/user-attachments/assets/e7873205-e172-4d54-85d6-c83d939a984a" />
<img width="1613" height="789" alt="image" src="https://github.com/user-attachments/assets/dbb28694-1c23-436f-b8e1-ecec65eeefb1" />

I ran CheckM on all bins from D1 (oxic) and D3 (hypoxic). Its mainly used to estimate completeness meaning how much of a genome we captured and contamination which means how much extra noise from other genomes leaked in. Higher completeness and low contamination means a cleaner, more usable MAG for downstream steps like taxonomy and annotation.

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

The threshold I used was higher than the usual community suggested one around >90%/<5%, as I believe it gave a good balance between being not too specific and not too sensitive for our specific dataset of highly diverse metagenomic sample. Also, for my analysis as D1 was more fragmented than D3, so a hard 90/5 cutoff would have dropped several otherwise good D1 bins and biased comparison toward D3. The 85/5.5 rule lets me keep comparable bins from both 
and resulting in a bias.

Both sites produced solid MAGs, but D3 includes a couple that are exceptionally clean (near 0 contamination), which matches the idea that some adapated hypoxic taxa are abundant and assemble/bin more cleanly.

# Annotations

After I selected my good bins from CheckM, the next step was annotating them so I know what genes they actually have.Prokka was used for this. It’s a fast, standard tool for prokaryote genomes that takes each bin and predicts genes (CDS), tRNAs, rRNAs, and assigns functions where possible. Prokka was a good choice here because its fast,runs quickly on lots of bins, consistently follows a same pipeline across all MAGs so results are comparable, and it gives clean outputs that can be plugged straight for downstream analysis. 


Prokka annotation summary for selected MAGs:


<img width="397" height="297" alt="image" src="https://github.com/user-attachments/assets/c6566c41-c06b-4edb-92a5-a332ffe65e15" />

# Phylogenetic placement

After building the MAGS from the assembly and binning, the next step was to find out where they sit on the bacterial/archaeal family tree. In other words, I wanted to assign each MAG a proper taxonomy and place it in a trusted reference tree so I can see the diversity in my samples and how these microbes are related. For this, I used GTDB-Tk, which uses GTDB to pull out marker genes, compare them to references, and give each MAG a standardized taxonomic label and a spot on the tree. This makes the names consistent and will let me compare D1 vs D3 backed  with a solid history :) .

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


