## Pilon: Polishing assemblies
Notes:
* Memory requirements: Estimated 1 Gb of Memory for every Mb of sequence. Use `java -d64 -Xmx2t` for allocating 2 Tb to a Java JVM as the maximum heap size.    
* Pilon is optimised for Illumina data, but the BAM can contain any sequences, e.g. from PacBio.
* Pilon can be used in the same way with a BAM file from LongRanger to polish with 10X genomics data.

Making an Illumina read bam:
```
#!/usr/bin/env bash
module load bioinfo-tools bwa samtools
CPUS="${SLURM_NPROCS:-8}"
JOB=$SLURM_ARRAY_TASK_ID

DATA_DIR=/path/to/sequences
FASTA_DIR=/path/to/assemblies
FILES=( $FASTA_DIR/*-spades_assembly/scaffolds.fasta )

align_reads () {
	ASSEMBLY="$1" 					# The assembly is the first parameter to this function
	READ1="$2" 					# The first read pair is the second parameter to this function
	READ2="$3" 					# The second read pair is the third parameter to this function
	PREFIX=$SAMPLE_PREFIX				# Make a prefix from the file names
	ln -s -T "$1" "${PREFIX}.fasta"
	bwa index "${PREFIX}.fasta"				# Index the assembly prior to alignment
	bwa mem -t "$CPUS" "${PREFIX}.fasta" "$READ1" "$READ2" | samtools sort -@ "$CPUS" -T "$SNIC_TMP/$PREFIX" -O BAM -o "${PREFIX}_bwa_alignment.bam" -
	samtools index "${PREFIX}_bwa_alignment.bam"
	samtools flagstat "${PREFIX}_bwa_alignment.bam" > "${PREFIX}_bwa_alignment.stats"
}

FASTA="${FILES[$JOB]}"
SAMPLE_PREFIX=$(basename "${FASTA%-spades_assembly*}" )
mkdir -p bams
cd bams
align_reads "$FASTA" "$DATA_DIR/${SAMPLE_PREFIX}_R"{1,2}.fastq.gz
cd ..
```

Command:
```
#!/usr/bin/env bash
module load bioinfo-tools Pilon
CPUS="${SLURM_NPROCS:-4}"
JOB=$SLURM_ARRAY_TASK_ID

DATA_DIR=/path/to/bams
FILES=( $DATA_DIR/*_bwa_alignment.bam )

apply_pilon () {
	BAM=$1
	PREFIX=$( basename ${BAM%_bwa_alignment.bam} )
	FASTA=${BAM%_bwa_alignment.bam}.fasta
	java -jar "$PILON_HOME/pilon.jar" --threads "$CPUS" --genome "$FASTA" --frags "$BAM" --outdir "${PREFIX}-polished_spades_assembly" --output "${PREFIX}-polished_spades_assembly" --tracks --changes
}

ALIGNMENT="${FILES[$JOB]}"
apply_pilon "$ALIGNMENT"
```
