```bash
**Step1 - Fastqc**

#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 00:20:00
#SBATCH -J RNA_trimmed_QC
#SBATCH --mail-type=ALL
#SBATCH --mail-user ashmeet-singh.dosanjh.3744@student.uu.se
#SBATCH --output=%x.%j.out

module load bioinfo-tools
module load FastQC

fastqc /home/ashdos28/scripts/step2_trim/D1_RNAOX_1_trimmed.fastq.gz \
       /home/ashdos28/scripts/step2_trim/D1_RNAOX_2_trimmed.fastq.gz \
       /home/ashdos28/scripts/step2_trim/D3_RNAHO_1_trimmed.fastq.gz \
       /home/ashdos28/scripts/step2_trim/D3_RNAHO_2_trimmed.fastq.gz \
       -o RNA_trimmed_qc
---

**Step 2 - Trimmomatic**

This script performs trimming of paired-end RNA reads using **Trimmomatic**.

```bash
#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 00:30:00
#SBATCH -J trimmomatic_rna_paper3
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ashmeet-singh.dosanjh.3744@student.uu.se
#SBATCH --output=%x.%j.out

# Load modules
module load bioinfo-tools
module load trimmomatic/0.39

# Define directories
INPUT_DIR=/home/ashdos28/Raw_data
OUTPUT_DIR=/home/ashdos28/scripts/step2_trim
LOG_DIR=/home/ashdos28/scripts/log1

# Create directories if they don't exist
mkdir -p $LOG_DIR
mkdir -p $OUTPUT_DIR

# Process each pair of RNA samples
SAMPLES=("D1_RNAOX_" "D3_RNAHO_")

for SAMPLE in "${SAMPLES[@]}"; do
    echo "Processing $SAMPLE"

    trimmomatic PE \
        -threads 2 \
        -phred33 \
        $INPUT_DIR/${SAMPLE}1.fastq.gz \
        $INPUT_DIR/${SAMPLE}2.fastq.gz \
        $OUTPUT_DIR/${SAMPLE}1_trimmed.fastq.gz \
        $OUTPUT_DIR/${SAMPLE}1_unpaired.fastq.gz \
        $OUTPUT_DIR/${SAMPLE}2_trimmed.fastq.gz \
        $OUTPUT_DIR/${SAMPLE}2_unpaired.fastq.gz \
        ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
        LEADING:3 \
        TRAILING:3 \
        SLIDINGWINDOW:4:15 \
        MINLEN:36 \
        > $LOG_DIR/${SAMPLE}trimmomatic.log 2>&1
done

echo "Trimming completed for all samples"

**# Step3- Assembly**

#!/bin/bash -l
#SBATCH -A uppmax2025-3-3            # Account name
#SBATCH -M snowy                      # Cluster name
#SBATCH -p core                       # Partition to use (core)
#SBATCH -n 4                          # Number of CPU cores
#SBATCH -t 12:00:00                   # Maximum runtime (increase if needed)
#SBATCH -J megahit_assembly_D3           # Job name
#SBATCH --mail-type=ALL               # Email notifications for job state changes
#SBATCH --mail-user=ashmeet-singh.dosanjh.3744@student.uu.se  # Your email address
#SBATCH --output=%x.%j.out            # Standard output and error (jobname.jobid.out)

# Load necessary modules
module load bioinfo-tools
module load megahit/1.2.9

# Create output directory if it doesn't exist
OUTPUT_DIR=/home/ashdos28/scripts

# Debugging: Check the start time
echo "Start time: $(date)"

# Check the size of input files to ensure they are not empty
echo "Checking input file sizes..."
ls -lh /home/ashdos28/Raw_data/D3_DNAHO_1.fastq.gz
ls -lh /home/ashdos28/Raw_data/D3_DNAHO_2.fastq.gz

# Run the megahit command with parameters
echo "Running megahit..."
megahit -1 /home/ashdos28/Raw_data/D3_DNAHO_1.fastq.gz \
        -2 /home/ashdos28/Raw_data/D3_DNAHO_2.fastq.gz \
        --k-min 21 \
        --k-max 121 \
        --k-step 10 \
        --min-contig-len 200 \
        --out-prefix D3_DNAHO \
# Debugging: Check the start time
echo "Start time: $(date)"

# Check the size of input files to ensure they are not empty
echo "Checking input file sizes..."
ls -lh /home/ashdos28/Raw_data/D3_DNAHO_1.fastq.gz
ls -lh /home/ashdos28/Raw_data/D3_DNAHO_2.fastq.gz

# Run the megahit command with parameters
echo "Running megahit..."
megahit -1 /home/ashdos28/Raw_data/D3_DNAHO_1.fastq.gz \
        -2 /home/ashdos28/Raw_data/D3_DNAHO_2.fastq.gz \
        --k-min 21 \
        --k-max 121 \
        --k-step 10 \
        --min-contig-len 200 \
        --out-prefix D3_DNAHO \
        --verbose

# Debugging: Check the end time
echo "End time: $(date)"

# Check if the assembly was successful and print the result
if [[ $? -eq 0 ]]; then
  echo "Assembly completed successfully."
else
  echo "Assembly failed."
fi

**# Step 3.2 Binning**

!/bin/bash

#SBATCH -A uppmax2025-3-3            # Account name
#SBATCH -M snowy                      # Cluster name
#SBATCH -p core                       # Partition to use (core)
#SBATCH -n 4                          # Number of CPU cores
#SBATCH -t 09:00:00                   # Maximum runtime (increase if needed)
#SBATCH -J metabat2_binning           # Job name
#SBATCH --mail-type=ALL               # Email notifications for job state changes
#SBATCH --mail-user=ashmeet-singh.dosanjh.3744@student.uu.se  # Your email address
#SBATCH --output=%x.%j.out            # Standard output and error (jobname.jobid.out)

# Load necessary modules
module load bioinfo-tools
module load MetaBat/2.12.1            # Loading the correct MetaBat2 version

# Define input/output directories and files for D1 and D3
OUTDIR_D1="/home/ashdos28/scripts/metabat2_out_D1"
OUTDIR_D3="/home/ashdos28/scripts/metabat2_out_D3"
D1_CONTIGS="/home/ashdos28/scripts/megahit_outD1/D1_DNAOX.contigs.fa"
D3_CONTIGS="/home/ashdos28/scripts/megahit_out/D3_DNAHO.contigs.fa"

# Create output directories if they don't exist
mkdir -p $OUTDIR_D1
mkdir -p $OUTDIR_D3

# Run MetaBAT2 binning for D1 and D3
echo "Running MetaBAT2 for D1..."
metabat2 -i $D1_CONTIGS -o $OUTDIR_D1/D1_binning

echo "Running MetaBAT2 for D3..."
metabat2 -i $D3_CONTIGS -o $OUTDIR_D3/D3_binning

echo "MetaBAT2 binning completed."

**# Step 4 CheckM**

#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 6
#SBATCH -t 08:00:00
#SBATCH -J checkm_binning_quality
#SBATCH --mail-type=ALL
#SBATCH --mail-user=asdo3744@student.uu.se
#SBATCH --output=%x.%j.out

# Load required modules
module load bioinfo-tools
module load CheckM/1.0.12

# Input bin directories
bins_D1="/home/ashdos28/scripts/metabat2_out_D1"
bins_D3="/home/ashdos28/scripts/metabat2_out_D3"

# Output directories
out_D1="/home/ashdos28/scripts/checkm_out_D1"
out_D3="/home/ashdos28/scripts/checkm_out_D3"
mkdir -p "$out_D1" "$out_D3"

# Run CheckM on D1 bins
checkm lineage_wf -x fa \
  "$bins_D1" "$out_D1" \
  -t 6 -f "$out_D1/checkm_summary.txt"

# Run CheckM on D3 bins
checkm lineage_wf -x fa \
  "$bins_D3" "$out_D3" \
  -t 6 -f "$out_D3/checkm_summary.txt"

echo " CheckM binning quality assessment complete for both D1 and D3."

**# Step 5 GTDBK**

#!/bin/bash -l

#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 16
#SBATCH -t 08:00:00
#SBATCH -J gtdbtk_job
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ashdos28@rackham.uppmax.uu.se
#SBATCH --output=%x.%j.out

# Load modules
module load bioinfo-tools
module load GTDB-Tk/2.4.0

# Define input and output directories
BINS_DIR="/home/ashdos28/scripts/quality_bins"
GTDB_OUT="/home/ashdos28/scripts/gtdbtk_out"

# Create output directory if it doesn't exist
mkdir -p "$GTDB_OUT"

# Run GTDB-Tk classify workflow
gtdbtk classify_wf \
  --genome_dir "$BINS_DIR" \
  --out_dir "$GTDB_OUT" --extension fa \
  --cpus 16 --skip_ani_screen

echo "GTDB-Tk classification complete!"

**# Step 6 Prokka**

!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 06:00:00
#SBATCH -J prokka_annotation
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ashdos28@rackham.uppmax.uu.se
#SBATCH --output=%x.%j.out

# Load required modules
module load bioinfo-tools
module load prokka/1.45-5b58020

# Set input and output directories
BIN_DIR="/home/ashdos28/scripts/quality_bins"
OUTBASE="/home/ashdos28/scripts/prokka_output"

# Create output base directory if it doesn't exist
mkdir -p "$OUTBASE"

# Annotate each high-quality bin
for BIN in "$BIN_DIR"/*.fa; do
    BASENAME=$(basename "$BIN" .fa)
    OUTDIR="$OUTBASE/$BASENAME"

    echo "Annotating $BASENAME..."

    prokka --outdir "$OUTDIR" \
           --prefix "$BASENAME" \
           --cpus 4 \
           --force \
           "$BIN"
done

**# Step 7 Bwa-mapping**

!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 10:00:00
#SBATCH -J bwa_alignment
#SBATCH --mail-type=ALL
#SBATCH --mail-user=asdo3744@student.uu.se
#SBATCH --output=%x.%j.out

# Load modules
module load bioinfo-tools
module load bwa/0.7.18
module load samtools

# Define variables for RNA data and bin locations
RNA_DIR="/home/ashdos28/scripts/step2_trim"
BINS_DIR="/home/ashdos28/scripts/quality_bins"
ALIGNMENT_DIR="/home/ashdos28/scripts/BWA_TRYOUT"

# Create output directory if it doesn't exist
mkdir -p $ALIGNMENT_DIR

# Function to align reads for a given sample
align_reads() {
    local sample=$1
    local r1=$2
    local r2=$3

    for BIN in $BINS_DIR/*.fa; do
        BIN_NAME=$(basename $BIN .fa)

        # Index the bin
        bwa index $BIN
       # Align RNA reads to bin, sort the output, and convert to BAM
        bwa mem -t 4 $BIN $r1 $r2 | \
            samtools view -@ 4 -Sb - > $ALIGNMENT_DIR/${BIN_NAME}_${sample}_aligned.bam
        samtools sort -@ 4 $ALIGNMENT_DIR/${BIN_NAME}_${sample}_aligned.bam -o $ALIGNMENT_DIR/${BIN_NAME}_${sample}_aligned.sorted.bam

        # Index the BAM file
        samtools index $ALIGNMENT_DIR/${BIN_NAME}_${sample}_aligned.sorted.bam
    done
}

# Align reads for D1
align_reads "D1" "$RNA_DIR/D1_RNAOX_1_trimmed.fastq.gz" "$RNA_DIR/D1_RNAOX_2_trimmed.fastq.gz"

# Align reads for D3
align_reads "D3" "$RNA_DIR/D3_RNAHO_1_trimmed.fastq.gz" "$RNA_DIR/D3_RNAHO_2_trimmed.fastq.gz"

**# Step 8 HTSEQ**

#!/bin/bash -l
#SBATCH -A uppmax2025-3-3
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 06:00:00
#SBATCH -J htseq_with_cleaning
#SBATCH --mail-type=ALL
#SBATCH --mail-user=asdo3744@student.uu.se
#SBATCH --output=%x.%j.out

# Load modules
module load bioinfo-tools
module load htseq/2.0.2
module load python3/3.12.7

# Define paths
PROKKA_DIR="/home/ashdos28/scripts/prokka_output"
ALIGNMENTS_DIR="/home/ashdos28/scripts/BWA_TRYOUT"
HTSEQ_OUTPUT="/home/ashdos28/scripts/HTSEQ"

# Create output directory if it doesn't exist
mkdir -p "$HTSEQ_OUTPUT"

# Loop through each Prokka bin directory
for bin_dir in "$PROKKA_DIR"/D*_bin*; do
    bin_name=$(basename "$bin_dir")
    gff_file="${bin_dir}/${bin_name}.gff"
    cleaned_gff="${bin_dir}/${bin_name}.cleaned.gff"

    echo "Processing $bin_name..."

    # Step 1: Verify GFF file exists
    if [ ! -f "$gff_file" ]; then
        echo "  GFF file not found: $gff_file. Skipping $bin_name."
      continue
    fi

    # Step 2: Clean the GFF to only include CDS features
    echo "Cleaning GFF file for $bin_name..."
    awk '$3 == "CDS" || /^#/' "$gff_file" > "$cleaned_gff"

    if [ ! -s "$cleaned_gff" ]; then
        echo "  Cleaned GFF file is empty or not created: $cleaned_gff. Skipping $bin_name."
        continue
    fi

    # Step 3: Run HTSeq-count for both D1 and D3 alignments
    for origin in D1 D3; do
        bam_file="${ALIGNMENTS_DIR}/${bin_name}_${origin}_aligned.sorted.bam"
        htseq_output="${HTSEQ_OUTPUT}/${bin_name}_${origin}_counts.txt"

        # Check BAM file exists
  if [ ! -f "$bam_file" ]; then
            echo "  BAM file not found: $bam_file. Skipping ${bin_name}_${origin}."
            continue
        fi

        echo "Running HTSeq-count for ${bin_name} using ${origin} alignment..."
        htseq-count -f bam -r pos -s no -t CDS -i ID "$bam_file" "$cleaned_gff" > "$htseq_output"

        if [ -s "$htseq_output" ]; then
            echo "  HTSeq-count completed successfully for ${bin_name}_${origin}."
        else
            echo "  HTSeq-count failed for ${bin_name}_${origin}."
        fi
    done

    echo "Completed $bin_name."
    echo "---------------------------------"
done