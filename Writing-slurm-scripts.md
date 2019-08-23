# SLURM scripts

Uppmax uses the job scheduler SLURM to distribute scripts for execution to a high performance computer cluster. 
Submitting scripts to SLURM on Uppmax is the same regardless of which host you may be connected to, e.g. Rackham, Bianca.

## Writing a SLURM batch script

Code snippets are given on this wiki to aid users in running tools. Often many are written specifically with SLURM in mind.
They often will contain the variable `$SLURM_NPROCS`. 

For example: