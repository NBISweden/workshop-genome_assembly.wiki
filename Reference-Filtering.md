## Filtering by Reference: Filtering human data that shares genomic sequence with a virus.
Notes:
* Dependencies: BWA, Samtools
* Virus is the genome of interest, Human is the contaminating sequence.

Slurm job index command:
```bash
(
FILES=( $DATA_DIR/*_paired_R1.fastq.gz )
echo "Index = 0-$((${#FILES[@]}-1))"
for INDEX in "${!FILES[@]}"; do
  printf "%s\t%s\n" "$INDEX" "${FILES[$INDEX]}"
done
) | less -SR
```

Command:
```bash
#!/usr/bin/env bash

module load bioinfo-tools bwa samtools

CPUS="${SLURM_NPROCS:-8}"
JOB=$SLURM_ARRAY_TASK_ID

REFERENCE_DIR=/path/to/references
VIRUS_REFERENCE="${REFERENCE_DIR}/Virus/Virus.fasta.gz"
HUMAN_REFERENCE="${REFERENCE_DIR}/GRCh38/GCA_000001405.15_GRCh38_genomic.fna.gz"
DATA_DIR=/path/to/reads
FILES=( $DATA_DIR/*_paired_R1.fastq.gz )

apply_human_filter () {
	READ1="$1"        # Read 1 of the read pair to be screened
	READ2="$2"        # Read 2 of the read pair to be screened

	PREFIX=$(basename "${READ1%_R1*}")

	bwa mem -t "$CPUS" "$VIRUS_REFERENCE" "$READ1" "$READ2" | samtools sort -@ "$CPUS" -T "$SNIC_TMP/$PREFIX" -O BAM -o "${PREFIX}_bwa_virus_alignment.bam" -
	bwa mem -t "$CPUS" "$HUMAN_REFERENCE" "$READ1" "$READ2" | samtools sort -@ "$CPUS" -T "$SNIC_TMP/$PREFIX" -O BAM -o "${PREFIX}_bwa_human_alignment.bam" -
	(
		samtools index "${PREFIX}_bwa_virus_alignment.bam"
		samtools flagstat "${PREFIX}_bwa_virus_alignment.bam" > "${PREFIX}_bwa_virus_alignment.bam.stats"
	) &
	(
		samtools index "${PREFIX}_bwa_human_alignment.bam"
		samtools flagstat "${PREFIX}_bwa_human_alignment.bam" > "${PREFIX}_bwa_human_alignment.bam.stats"
	) &

	wait

	# Read names of reads aligned to X_REFERENCE
	samtools view -@ "$CPUS" -F 4 "${PREFIX}_bwa_virus_alignment.bam" | cut -f1 | sort -u -o "${PREFIX}_virus_aligned_reads.tsv"
	samtools view -@ "$CPUS" -F 4 "${PREFIX}_bwa_human_alignment.bam" | cut -f1 | sort -u -o "${PREFIX}_human_aligned_reads.tsv"
	samtools view -@ "$CPUS" "${PREFIX}_bwa_human_alignment.bam" | cut -f1 | sort -u -o "${PREFIX}_all_reads.tsv"

	# Set difference of HUMAN - VIRUS  # sort $1 $2 $2 | uniq -u
	sort --parallel="$CPUS" "${PREFIX}_human_aligned_reads.tsv" "${PREFIX}_virus_aligned_reads.tsv" "${PREFIX}_virus_aligned_reads.tsv" | uniq -u > "${PREFIX}_human_only_aligned_reads.tsv"

	# Set difference of ALL - HUMAN
	sort --parallel="$CPUS" "${PREFIX}_all_reads.tsv" "${PREFIX}_human_only_aligned_reads.tsv" "${PREFIX}_human_only_aligned_reads.tsv" | uniq -u > "${PREFIX}_no_human_reads.tsv"

	# Extract reads - the tsv can have over 30 million entries to match.
	join -t ' ' <( zcat "$READ1" | paste - - - - | sort -k1,1 ) <( sed 's/^/@/' "${PREFIX}_no_human_reads.tsv" ) | tr '\t' '\n' | pigz -c > "${PREFIX}_no_human_R1.fastq.gz" &
	join -t ' ' <( zcat "$READ2" | paste - - - - | sort -k1,1 ) <( sed 's/^/@/' "${PREFIX}_no_human_reads.tsv" ) | tr '\t' '\n' | pigz -c > "${PREFIX}_no_human_R2.fastq.gz" &

	wait
}

FASTQ="${FILES[$JOB]}"
apply_human_filter "$FASTQ" "${FASTQ/_R1./_R2.}"
```
