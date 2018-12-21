# Supernova assembler

Notes: 
* NGI has a pipeline, NGI-NeutronStar, for supernova, quast, busco, and multi-qc.

### Running Supernova

```bash
#! /usr/bin/env bash

set -ueo pipefail

export PATH="$PATH:/path/to/supernova-2.1.1"

RUNID='eg_species_name'
FASTQDIR='/path/to/fastq/directory'

# Calculate number of reads required for 56x coverage: if number_of_reads < total number reads in data, then use all
# Genome_size * 56 / read_length = number_of_reads
MAXREADS=all

# Assemble reads
supernova run --id="$RUNID" --fastqs="$FASTQDIR" --maxreads="$MAXREADS"

# Create different output styles
supernova mkoutput --style=raw --asmdir ${RUNID}/outs/assembly --outprefix=${RUNID}_assembly_raw
supernova mkoutput --style=megabubbles --asmdir ${RUNID}/outs/assembly --outprefix=${RUNID}_assembly_megabubbles
supernova mkoutput --style=pseudohap --asmdir ${RUNID}/outs/assembly --outprefix=${RUNID}_assembly_pseudohap1
supernova mkoutput --style=pseudohap2 --asmdir ${RUNID}/outs/assembly --outprefix=${RUNID}_assembly_pseudohap2

```