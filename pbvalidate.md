## Validate PacBio datasets

`pbvalidate` is a tool available with the SMRT Tools / SMRT Link package. See [[SMRT Tools]] for usage options. 

### Validate a PacBio BAM file:

```bash
pbvalidate ${PREFIX}.subreads.bam
```

### Validate a PacBio Fasta file:

```bash
pbvalidate ${PREFIX}.fasta
```

### Validate a PacBio XML data set:

```bash
pbvalidate ${PREFIX}.subreadset.xml
```