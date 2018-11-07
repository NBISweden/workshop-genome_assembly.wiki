## Blast: Taxonomic classification of sequences
Notes:
* Each contig may have many hits to different organisms
* `$BLASTDB` is set from the `module load` call to blast.
* `-outfmt 6` is the tabular non-commented output. It does not include sequences with no hit, hence the inclusion of all remaining sequence names for `ktImportTaxonomy`.
* Dependencies: Blast, Krona.
* `ktImportTaxonomy`, and `blobtools` only use the first three columns of output. If column 2 is empty, the result is treated as unclassified.

Command:
```
#!/usr/bin/env bash
module load bioinfo-tools blast Krona
CPUS="${SLURM_NPROCS:-8}"
JOB=$SLURM_ARRAY_TASK_ID

FASTA_DIR=/path/to/assemblies
FILES=( $FASTA_DIR/*.fasta )

set_difference () {
	sort "$1" "$2" "$2" | uniq -u
}
apply_blast () {
	ASSEMBLY="$1" # The assembly is the first parameter to this function
	PREFIX=$( basename "${ASSEMBLY}" .fasta )
	echo "Blast: $ASSEMBLY"
	# Full tabular output columns - qseqid staxids bitscore qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames sskingdoms stitle
	blastn -task megablast -query "$ASSEMBLY" -db "$BLASTDB/nt" -outfmt '6 qseqid staxids bitscore std sscinames sskingdoms stitle' \
		-culling_limit 5 -num_threads "$CPUS" -evalue 1e-25 -out "${PREFIX}_blast_alignment.tsv"
	# Blast tabular output does not include `no hit`. The set difference is used to include remaining unclassified sequence.
	ktImportTaxonomy <( cat <( cut -f1,2 "${PREFIX}_blast_alignment.tsv" | sort -u ) <( set_difference <( grep ">" "$ASSEMBLY" | cut -c2- ) <(cut -f1 "${PREFIX}_blast_alignment.tsv" ) )) -o "${PREFIX}_blast_alignment.html"
}

FASTA="${FILES[$JOB]}"
apply_blast "$FASTA"
```
