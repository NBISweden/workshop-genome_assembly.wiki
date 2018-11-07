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

A primary difference between Mate pair and Paired end data, besides the insert size, is the orientation of the reads. This depends on the library preparation kit used to make the library. In the figure below, mate pairs are prepared using different kits in B and C, changing the orientation of the reads in the resulting data.

![The difference in orientation between Paired end and Mate pair reads](https://media.springernature.com/original/springer-static/image/chp%3A10.1007%2F978-1-4939-7216-6_3/MediaObjects/394542_1_En_3_Fig1_HTML.gif)

## Pacific Biosciences

#### Description:

The Pacific Biosciences platform (PacBio) is a single molecule sequencing platform, meaning the DNA is not amplified. Long fragments of double-stranded DNA are ligated to hairpin adapters at both ends of the DNA molecule. This construct is then loaded into a zero-mode waveguide on a SMRT chip, where the molecule is denatured and sequenced. A polymerase attaches itself to the single stranded DNA circle, and light signals are captured at each phospholinked nucleotide incorporation in the zero-mode waveguide. The sequences of light signals are then translated into nucleotides. These sequences are known as polymerase reads, and potentially contain multiple copies of the DNA molecule in both the forward and reverse directions, and the hairpin adapter sequence. After processing the polymerase reads to remove adapter sequence, subreads are left. If these subreads are processed further, the result are Circular consensus reads (CCS), alternatively known as Reads of Insert (RoI). De novo assemblies typically use PacBio subread data as input.

#### Diagram of the data:

![A diagram of Pacific Biosciences data](http://files.pacb.com/software/smrtanalysis/2.2.0/doc/smrtportal/help/!SSL!/Webhelp/3Part_Reads_Def.png)

#### Video of the sequencing process:

[![PacBio Single Molecule sequencing](http://img.youtube.com/vi/WMZmG00uhwU/0.jpg)](http://www.youtube.com/watch?v=WMZmG00uhwU)

## Oxford Nanopore

#### Description:

Oxford Nanopore Technologies (ONT) is another single molecule sequencing technology, that is quickly rising in popularity. 
DNA is mixed with processive enzymes, that upon approaching a nanopore, feed single strands through the nanopore apertures. An electrical current is passed through each nanopore and the disruption measured as each base is fed through. These electrical signals are then translated into nucleotide sequences. 

#### Diagram of the data:

![Oxford Nanopore Sequencing](https://media.nature.com/lw685/nature-assets/nature/journal/v550/n7675/images/550285a-i2.jpg)

#### Video of the sequencing process:

[![ONT Single Molecule sequencing](http://img.youtube.com/vi/GUb1TZvMWsw/0.jpg)](http://www.youtube.com/watch?v=GUb1TZvMWsw)

## 10X Genomics

#### Description:

10X Genomics genome sequencing takes advantage of both long reads and short read sequencing.
Molecules from high molecular weight genomic DNA are partitioned into GEMs using the Chromium Controller device. GEMs are gel-emlusion droplets that each contain approximately 10 HMW gDNA molecules mixed with barcoded primers and incubation enzymes. GEMs undergo isothermal incubation which generates 10X barcoded amplicons, such that every fragment from the same GEM has a common 10X barcode. These amplicons are then suitable for Paired End sequencing using the Illumina platform. Although there are approximately 10 molecules per GEM, it's highly unlikely that two molecules from the same locus from opposing haplotypes will have the same 10X barcode. 

#### Diagram of the data:

![10X Genomics sequencing](https://static.projects.iq.harvard.edu/files/styles/os_files_xxlarge/public/bauercore/files/genomeprotocol.png?m=1515698324&itok=cr6wmvd5)

The amplicons are sequenced on the Illumina platform, where the first 16bp of read 1 contain the 10X barcode.

![10X Genomics amplicon sequencing](data:image/png;base64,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)

#### Video of the sequencing process:

[![10X Genomics genome sequencing](http://img.youtube.com/vi/aUyFzwRFWJQ/0.jpg)](http://www.youtube.com/watch?v=aUyFzwRFWJQ)

