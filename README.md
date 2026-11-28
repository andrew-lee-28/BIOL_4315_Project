# BIOL_4315_Project
This is a wild-yeast genome processing pipeline for Oxford Nanopore long-reads.
This project was built on Mac. Attempting to make this work on Windows is your job. 
This project does not contain the actual data used.
This project will require downloading data from eggNOG databases, NCBI, and other such sites.
For more details on the exact methodologies used, please consult the .RMD file.

Starting from the fastq file, this pipeline:
1) converts fastq files to gzip
2) generates reports to evaluate contig quality 
3) cleans contigs
4) assembles the genome
5) genereates reports for genome assembly quality
6) annotates the genome
7) generates a BLAST database for the genome

The following tools are used from conda:
- gzip
- Sequali
- filtlong
- flye
- medaka 
- eggnogMapper
- BLAST+


The following containers are used from Docker:
- busco 
- quast
- funannotate

The following packages are used from R:
- Rqc
- stringr
- QuasR
- fastqcr
- tidyverse
- GO.db
- AnnotationDbi

