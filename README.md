# Overview
A SLURM batch script for generating a STAR genome index from a reference genome FASTA file and a GFF/GTF annotation file.
This is a required preprocessing step before read alignment in any RNA-seq pipeline using STAR.
Before STAR can align RNA-seq reads to a reference genome, it needs to build a genome index — a set of binary files that allow STAR to perform fast and memory-efficient alignments.
This script automates that indexing step on an HPC cluster using SLURM job scheduling.

# Notes before performing genome indexing
For --genomesDAindexNbases the number is max 14, formula = ' log2(genome length)/2-1 '(round down). First do the log2 value to the genome size in bytes, then divide by 2 and then subtract 1 from it. Round down the value and if possible take even one lower value. \
\
This parameter must be set correctly based on genome size. For large genomes (e.g., human, ~3 Gb), the default value of 14 is used. For small genomes like fungi (~40–50 Mb), STAR requires a lower value — typically 11. Using the default on a small genome will cause STAR to either crash or produce a corrupted index. \
\
--sjdbGTFfeatureExon CDS is non-standard \
By default, STAR expects 'exon' features in the GTF/GFF for building the splice junction database. This script uses CDS instead, which is appropriate for GFF files from some fungal databases (e.g., FungiDB) where 'exon' features may be absent or incomplete. If you switch to a genome annotated with standard GTF format, change this back to exon or remove the parameter entirely to use the STAR default. \
\
--sjdbOverhang 149 assumes 150 bp reads \
This value must equal read length minus 1. If your RNA-seq reads are a different length (e.g., 100 bp reads → --sjdbOverhang 99), update this parameter accordingly. Using the wrong overhang reduces the accuracy of splice junction detection.

# SLURM script
```
#!/bin/bash

#SBATCH --profile=All
#SBATCH --job-name=genome_index
#SBATCH --account=ax
#SBATCH --cpus-per-task=8
#SBATCH --mem=20G
#SBATCH --time=2:00:00
#SBATCH --output=Alignment_output_and_error/genome_index-%j.out
#SBATCH --error=Alignment_output_and_error/genome_index-%j.err

# Load required module
module load star/2.7.11b

# Define directories
OUTPUT_DIR=/path to directory of fasta and annotation file/

GENOME_file=${OUTPUT_DIR}/genome.fa
gtf_file=${OUTPUT_DIR}/genome.gff

STAR --runThreadN 8 \
--runMode genomeGenerate \
--genomeDir "${OUTPUT_DIR}" \
--genomeFastaFiles ${GENOME_file} \
--sjdbGTFfile ${gtf_file} \
--sjdbGTFfeatureExon CDS \
#--sjdbGTFfeatureExon exon \    #use this if you're using a standard annotated genome with exon feature
--genomeSAindexNbases 11 \
--sjdbOverhang 149
```
