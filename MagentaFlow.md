# MagentaFlow

![MagentaLogo](https://raw.githubusercontent.com/quadram-institute-bioscience/gmh-sops/master/docs/magenta_banner_small.png)

## Metagenomics and Metaviromics pipeline

_MagentaFlow_ is a workflow for the analysis of _whole metagenome shotgun_ experiments (using _Illumina Paired-End libraries_).

It consists of:
1. QC (fastp 0.20.1)
1. Read-by-read analysis
   1. Taxonomic profiling with Kraken2 v2.0.8 using multiple databases:
       * RefSeq (Virus, Bacteria, Archea, Human), January 2019
       * GTDB (r89_54k), for Bacteria and Archea ([link](https://www.biorxiv.org/content/10.1101/712166v1))
       * (optionally) GTDB, Bacteria only ([link](https://github.com/hcdenbakker/GTDB_Kraken)), 2018
   1. Taxonomic profiling using MetaPhlan 3.0
   1. Functional profiling using Humann 3.0
1. _De novo_ assembly (MEGAHIT v1.2.9)
   1. Gene prediction (Metaprokka 1.14.6c)
   1. Binning (using both MaxBin 2.2.7 and MetaBat 2.15, refining and combining the two using DAS_Tool 1.1.2)
   1. Functional analysis (eggNOG mapper 2.0.1)
1. Backmapping (bbmap 38.57)
   1. Under costruction

### Workflow

![Workflow](https://github.com/quadram-institute-bioscience/gmh-sops/raw/master/docs/magenta_wf.png)