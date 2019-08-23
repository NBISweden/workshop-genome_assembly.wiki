# SLURM scripts

Uppmax uses the job scheduler SLURM to distribute scripts for execution to a high performance computer cluster. 
Submitting scripts to SLURM on Uppmax is the same regardless of which host you may be connected to, e.g. Rackham, Bianca.

## Writing a SLURM batch script

Code snippets are given on this wiki to aid users in running tools. Often many are written specifically with SLURM in mind.
They often will contain the variable `$SLURM_NPROCS` or `$SLURM_ARRAY_TASK_ID`. 

For example:
```
#!/usr/bin/env bash

module load bioinfo-tools FastQC

CPUS="${SLURM_NPROCS:-6}"
JOB=$SLURM_ARRAY_TASK_ID

DATA_DIR=/path/to/reads
FILES=( $DATA_DIR/*_R1.fastq.gz )

FASTQ=${FILES[$JOB]}
fastqc -t "$CPUS" "$FASTQ" "{$FASTQ/_R1./_R2.}"
```

In order to run this script via the SLURM job scheduler, this code should be copy and pasted into a plain text file, and saved as something like `my_script.sh`. For the code snippet above, I would name the script `run_fastqc.sh` for example.