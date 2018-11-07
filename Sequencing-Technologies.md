# Common Technologies used in De Novo Genome Assembly.

## Illumina

Illumina produces different types of libraries. The two most common for genomic data are Paired-end (PE) and Mate-pair (MP) libraries.

### Paired End Library

#### Description:

Illumina data is created by taking DNA and fragmenting it down to an approximate size, e.g 500bp. After ligating adapters and barcodes, the fragments are amplified on a flowcell in a process called Bridge-Amplification. Flourescently barcoded nucleotides are incorporated in cycles, and images are taken of the flowcell at each cycle to determine the incorporated nucleotide. The number of cycles determines the read length. The process is first applied to the forward strand, then the barcode, and finally the reverse strand. After processing, this results in two data files containing the forward and reverse ends of the DNA fragment, annotated with the barcode.  

#### Diagram of the data:

![Illumina Paired End Data description](https://www.frontiersin.org/files/Articles/77572/fgene-05-00005-HTML/image_m/fgene-05-00005-g001.jpg)

#### Video of the sequencing process:

[![Illumina Sequencing by Synthesis](http://img.youtube.com/vi/fCd6B5HRaZ8/0.jpg)](http://www.youtube.com/watch?v=fCd6B5HRaZ8)

### Mate pair Library

#### Description:

To produce Mate pair libraries, size selected long DNA fragments are labelled with biotin on both ends, and circularized using a linker. These DNA circles are then fragmented down to a size suitable for paired end sequencing. DNA fragments containing the biotin marker are then selected, and loaded onto the Illumina flowcell where it is sequenced using the method above. 
 
#### Diagram of the data:

![The difference between Paired end and Mate pair data](https://galaxyproject.org/tutorials/ngs/pe_mp.png)

## Pacific Biosciences

## Oxford Nanopore

## 10X Genomics
