# 2026_Stringent_response

Analysis of ribosome profiling data from E. coli MG1655 grown in MOPS minimal media and starved for P, N, or C

Developed by Allen Buskirk based on code by Anthony Veltri

Dependencies:

python 3.9.7
jupyterlab 3.3.2
numpy 1.24.3
pandas 1.4.1
pysam 0.18.0
biopython 1.79
bokeh 2.4.2
samtools 1.7
bowtie 1.3.0
BBTools suite (bbduk.sh for trimming)
fastqc

The raw sequencing data are available as FASTQ files and processed WIG files at the GEO.

Processing of the FASTQ files, mapping with bowtie, and storing ribosome density are all described in the "read processing" notebook. The pausing notebook describes the analyses of pausing using the stored ribosome density. 

The file cds_df.csv contains the alias, sequence, operon information for each coding sequence. This dataframe is used in conjunction with the density files for the pausing analyses.  

