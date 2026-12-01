# Bioinformatics command cheat-sheet

One-line commands for standard tools I use with HIV/SIV sequencing data,
kept here so I remember the options. `input.fasta`, `sample.bam` and `ref.fasta`
are placeholders.

- [MAFFT – multiple sequence alignment](#mafft)
- [samtools – BAM handling](#samtools)
- [bcftools – variants and consensus](#bcftools)
- [Running on a cluster](#running-on-a-cluster)

## MAFFT

```bash
# automatic strategy, 20 threads
mafft --auto --thread 20 input.fasta > aligned.fasta

# very large data sets: faster PartTree method
mafft --auto --parttree --thread 20 input.fasta > aligned.fasta

# fastest progressive alignment (one guide-tree iteration)
mafft --auto --retree 1 --thread 20 input.fasta > aligned.fasta

# custom gap penalties (opening 0.5, extension 0.1)
mafft --op 0.5 --ep 0.1 input.fasta > aligned.fasta

# every FASTA in a folder -> aligned/<name>_aligned.fasta
mkdir -p aligned
for f in *.fasta; do mafft --auto "$f" > "aligned/${f%.fasta}_aligned.fasta"; done
```

## samtools

```bash
samtools faidx ref.fasta                              # index a reference
samtools sort -o sample.sorted.bam sample.bam         # sort by coordinate
samtools index sample.sorted.bam                      # .bai index (needed for pileups)

# add a read group (needed by some callers)
samtools addreplacerg -r "ID:sample" -r "SM:sample" -r "PL:ILLUMINA" -o sample_rg.bam sample.bam

samtools view -c sample.bam                           # number of reads
samtools view -F 4 -b sample.bam > mapped.bam         # keep mapped reads only
samtools fasta sample.bam > reads.fasta               # BAM -> FASTA
samtools depth -a sample.sorted.bam > depth.txt       # per-position depth
```

## bcftools

```bash
# call variants and build a consensus sequence from one BAM
bcftools mpileup -Ou -f ref.fasta sample.sorted.bam | bcftools call -mv -Oz -o sample.vcf.gz
bcftools index sample.vcf.gz
bcftools consensus -f ref.fasta sample.vcf.gz > sample_consensus.fasta
```

## Running on a cluster

Run the same command for many files with a SLURM job array:

```bash
#!/bin/bash
#SBATCH --job-name=mafft
#SBATCH --cpus-per-task=20
#SBATCH --output=logs/%x_%A_%a.out
# submit with: ls *.fasta > files.txt; sbatch --array=1-$(wc -l < files.txt) align.sbatch files.txt

FILE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" "$1")
mafft --auto --thread "$SLURM_CPUS_PER_TASK" "$FILE" > "aligned/$(basename "$FILE")"
```

On SGE clusters use `#$ -t 1-N` and `$SGE_TASK_ID` instead.
