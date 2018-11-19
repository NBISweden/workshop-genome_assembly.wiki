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

For paired data, sequences can be either interleaved (read2 follows read1), or in separate files. If the read1 and read2 
are in separate files, then the sequence records are expected to be in the same order within both files.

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

### Illumina meta data

### PacBio meta data

## Fasta

Fasta files are another common format to store sequences, however without any accompanying quality information. A
sequence record can span any number of lines (known as multi-fasta), but contains two parts. The first part is the
unique sequence header, which starts with an `>` character. The second part is the sequence, which can span multiple
lines, as long sequences are often folded to a fixed width for display purposes. 

```
>sequence_id optional_data
ACGTACGTACGTACGTACGTACGTACGT
ACGTACGTACGTACGTACGTACGTACGT
ACGTACGTACGTACGTACGTACGTACGT
ACGTACGTACGTACGT
```

Possible problems:
* Illegal characters in the header (tool specific, e.g. `|` or whitespace )
* Empty sequence

## SAM/BAM

```
@HD VN:1.0  SO:coordinate
@SQ SN:1    LN:249250621    AS:NCBI37   UR:file:/data/local/ref/GATK/human_g1k_v37.fasta M5:1b22b98cdeb4a9304cb5d48026a85128
@SQ SN:2    LN:243199373    AS:NCBI37   UR:file:/data/local/ref/GATK/human_g1k_v37.fasta M5:a0d9851da00400dec1098a9255ac712e
@SQ SN:3    LN:198022430    AS:NCBI37   UR:file:/data/local/ref/GATK/human_g1k_v37.fasta M5:fdfd811849cc2fadebc929bb925902e5
@RG ID:UM0098:1 PL:ILLUMINA PU:HWUSI-EAS1707-615LHAAXX-L001 LB:80   DT:2010-05-05T20:00:00-0400 SM:SD37743  CN:UMCORE
@RG ID:UM0098:2 PL:ILLUMINA PU:HWUSI-EAS1707-615LHAAXX-L002 LB:80   DT:2010-05-05T20:00:00-0400 SM:SD37743  CN:UMCORE
@PG ID:bwa  VN:0.5.4
1:497:R:-272+13M17D24M  113 1   497 37  37M 15  100338662   0  CGGGTCTGACCTGAGGAGAACTGTGCTCCGCCTTCAG  0;==-==9;>>>>>=>>>>>>>>>>>=>>>>>>>>>>   XT:A:U   NM:i:0  SM:i:37 AM:i:0  X0:i:1  X1:i:0  XM:i:0  XO:i:0  XG:i:0  MD:Z:37 19:20389:F:275+18M2D19M 99  1   17644   0   37M =   17919   314  TATGACTGCTAATAATACCTACACATGTTAGAACCAT   >>>>>>>>>>>>>>>>>>>><<>>><<>>4::>>:<9 RG:Z:UM0098:1   XT:A:R  NM:i:0  SM:i:0  AM:i:0  X0:i:4  X1:i:0  XM:i:0  XO:i:0  XG:i:0
MD:Z:37
19:20389:F:275+18M2D19M 147 1   17919   0   18M2D19M    =   17644   -314   GTAGTACCAACTGTAAGTCCTTATCTTCATACTTTGT   ;44999;499<8<8<<<8<<><<<<><7<;<<<>><<   XT:A:R    NM:i:2  SM:i:0  AM:i:0  X0:i:4  X1:i:0  XM:i:0  XO:i:1  XG:i:2  MD:Z:18^CA19
9:21597+10M2I25M:R:-209 83  1   21678   0   8M2I27M =   21469   -244    CACCACATCACATATACCAAGCCTGGCTGTGTCTTCT   <;9<<5><<<<><<<>><<><>><9>><>>>9>>><>   XT:A:R    NM:i:2  SM:i:0  AM:i:0  X0:i:5  X1:i:0  XM:i:0  XO:i:1  XG:i:2  MD:Z:35
```

## HDF5

## GFA