# Common File Formats in De Novo Assembly

## Fastq

Fastq format is a common format to store sequencing data along with quality information. Each sequence record
spans four lines, and a Fastq file can contain from millions to billions of sequence records. The first line
of the sequence record is the header line. This starts with an `@` symbol followed by a unique string that
identifies the record uniquely. The second line contains the sequence. The third line starts with a `+` symbol
and optionally contains the unique header string again. The last line is ASCII encoded quality scores, one for each
base. Each symbol encodes a number, the quality score, which translates into a scaled probability score that is the
likelihood of that base being incorrect. Quality scores are generally expected by most tools to be Phred scaled, however
older formats have used other quality score value ranges.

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