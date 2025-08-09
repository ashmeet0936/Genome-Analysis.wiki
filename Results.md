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

