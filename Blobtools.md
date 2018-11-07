## Blobtools: Taxonomically annotated GC vs Read-depth plots

Notes:
* Needs `BAM` and `Blast` files as input.
* `Blast` input should be made using the format `-outfmt '6 qseqid staxids bitscore'`.

Command:
```
#!/usr/bin/env bash
PATH="$PATH:/path/to/blobtools"
CPUS="${SLURM_NPROCS:-1}"
JOB=$SLURM_ARRAY_TASK_ID

FASTA_DIR=/path/to/assemblies
FILES=( $FASTA_DIR/*.fasta )
BAM_DIR=/path/to/bams
BLAST_DIR=/path/to/blast

apply_blobtools () {
	ASSEMBLY="$1" 					# The assembly is the first parameter to this function
	BAM="$2" 					# The BAM file is the second parameter to this function
	BLAST="$3" 					# The BLAST file is the third parameter to this function
	PREFIX=$(basename "${ASSEMBLY}" .fasta ) 	# Create an output prefix
	blobtools create -i "$ASSEMBLY" -b "$BAM" -t "$BLAST" -o "${PREFIX}_blobtools"
	blobtools blobplot -i "${PREFIX}_blobtools.blobDB.json" -o "${PREFIX}_blobtools"
}

FASTA="${FILES[$JOB]}"
PREFIX=$(basename "$FASTA" .fasta)
apply_blobtools "$FASTA" "$BAM_DIR/${PREFIX}_bwa_alignment.bam" "$BLAST_DIR/${PREFIX}_blast_alignment.tsv"
```
