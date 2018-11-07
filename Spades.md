## Spades: Small genome assembler
Notes:
* Sequences stored in `assembly_graph.fastg` correspond to contigs before repeat resolution (edges of the assembly graph). Paths corresponding to contigs after repeat resolution (scaffolding) are stored in `contigs.paths` for viewing in Bandage.
* Check your reads are long enough for the `-k` values.
* In the GFA file, paths correspond to the contigs, and not the segments. 

Command:
```
#!/usr/bin/env bash
module load bioinfo-tools spades
CPUS="${SLURM_NPROCS:-16}"
JOB=$SLURM_ARRAY_TASK_ID

DATA_DIR=/path/to/reads
FILES=( $DATA_DIR/*_R1.fastq.gz )

apply_spades () {
	READ1="$1" 			# The first read pair is the first parameter to this function
	READ2="$2" 			# The second read pair is the second parameter to this function
	PREFIX=$(basename "${READ1%_R1*}")
	spades.py -k 21,33,55,77,99,127 --careful --pe1-1 "$READ1" --pe1-2 "$READ2" -o "${PREFIX}-spades_assembly"
}

FASTQ="${FILES[$JOB]}"
apply_spades "$FASTQ" "${FASTQ/_R1./_R2.}"
```
