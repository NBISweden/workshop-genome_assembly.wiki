# Common File Formats in De Novo Assembly

## Fastq

```
@sequence_specific_information
ACGTACGTACGTACGTACGTACGTACGTACGT
+
!"#$%&'()*+,-./0123456789:;<=>?@
```

Possible problems:
* Unexpected quality score encoding.
* Empty sequence.
* Varying sequence length for fixed length sequencing (prior processing).
* Quality score sequence length does not match sequence length
* Missing mate record for paired data.
* Merged data (e.g. from multiple runs, multiplexed samples)

## Fasta

## SAM/BAM

## HDF5

## GFA