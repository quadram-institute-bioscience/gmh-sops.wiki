# MagentaFlow
## Metagenomics and Metaviromics pipeline

_MagentaFlow_ is a workflow for the analysis of _whole metagenome shotgun_ experiments (using _Illumina Paired-End libraries_).

It consists of:
1. QC (fastp 0.20.1)
1. Read-by-read analysis
   1. Taxonomic profiling with Kraken2 v2.0.8 using multiple databases:
     * RefSeq
1. _De novo_ assembly
   1. Gene prediction
   1. Binning 
   1. Functional analysis ()