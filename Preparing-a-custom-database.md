# Welcome to the SLIMM wiki

**SLIMM** is a short for **S**pecies **L**evel **I**dentification of **M**icrobes from **M**etagenomes. As the name suggests it is a taxonomic identification tool that investigates which microorganisms are present in a sequenced sample. SLIMM requires a BAM/SAM alignment file as an input. One can use a read mapper of choice to map raw reads obtained from a sequencing machine to obtain the BAM/SAM file required as input for SLIMM.

In order to successfully run **SLIMM** follow the following steps:

1. _(If you are interested in Bacteria and Archaea groups, you can download an already [indexed reference genomes](ftp.mi.fu-berlin.de/pub/dadi/slimm/) for your corresponding read mapper and directly proceed to step 3)._  
Obtain reference genomes of your target group of microorganisms as a (multi) FASTA file. The sequence identifiers should be annotated with the taxonomic id of the organism using `ti` tag  as:

        >NZ_JFFH02000001.1|ti|1310720 . 
The position of the `ti` tag could be anywhere. We recommend using the provided slimm preprocessing python scripts to do so.

1. Index your reference genomes if necessary. _(Indexed reference genomes of Bacteria and Archaea groups are provided for Yara and Bowtie2 read mappers. Click [here](ftp.mi.fu-berlin.de/pub/dadi/slimm/) to download.)_

1. After doing the necessary quality control on your metagenomic sequences map them to the (indexed) reference genomes. Configure your read mapper to output secondary alignments. For example, you can use `--strata-rate 1` for yara-mapper and `-k 30` for bowtie2.

1. Download SLIMM databases from [here](ftp.mi.fu-berlin.de/pub/dadi/slimm/). If you used a c 

Read the following to get some insight about how to use the SLIMM.

[FAQ](FAQ)

[Getting SLIMM databases](Getting-slimm-databases)

[Download Binaries](https://github.com/seqan/slimm/releases/latest)

[Build from source](Build-from-source)
