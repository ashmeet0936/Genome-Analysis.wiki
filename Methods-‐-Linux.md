# 1. Read QC & Trimming
Input: raw *.fastq.gz in /home/ashdos28/Raw_data/

Tools: fastp or FastQC + Trimmomatic

Output: /home/ashdos28/scripts/step2_trim/*.fastq.gz

# 2. Assembly
Tool: MEGAHIT

Command:

bash
Copy
Edit
megahit \
  -1 step2_trim/D1_DNAOX_1.fastq.gz \
  -2 step2_trim/D1_DNAOX_2.fastq.gz \
  -o megahit_out_D1 \
  --k-min 21 --k-max 121 --k-step 10 --min-contig-len 200
Output: megahit_out_D*/final.contigs.fa

# 3. Binning
Tool: MetaBAT2

Command:

bash
Copy
Edit
metabat2 -i megahit_out_D1/final.contigs.fa \
         -o metabat2_out_D1/D1_binning
Output: metabat2_out_D*/D*_bin*.fa

# 4. Quality Control of Bins
Tool: CheckM

Criteria:

Completeness ≥ 85%

Contamination ≤ 5.5%

Selected bins placed into /home/ashdos28/scripts/quality_bins/

# 5. Phylogenetic Classification
Tool: GTDB‑Tk classify_wf & de_novo_wf

Input: quality_bins/*.fa

Output:

gtdbtk_out/classification_summary.tsv

gtdbtk_tree_out/bac120.tree & ar122.tree

# 6. Genome Annotation
Tool: Prokka

Script: prokka_annotation.sh loops over quality_bins/*.fa

Output: /home/ashdos28/scripts/prokka_output/<bin>/

# 7. Read Mapping & Coverage
Tool: BWA mem + samtools

Purpose: verify assembly support & calculate per‑genome coverage

Output: coverage text files in /home/ashdos28/scripts/bwa_out/