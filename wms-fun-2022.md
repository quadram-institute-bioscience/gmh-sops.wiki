# Functional profiling of WMS data

## Methods 

Raw sequences have been quality checked with SeqFu 1.8.5 (Telatin 2021) and filtered using Fastp (Chen 2018) to remove sequences with any bases below Phred 15. Human reads have been filtered using Kraken 2 (Wood 2019) against the Human genome (release _hg19_). The integrated pre-processing pipeline is available at [https://github.com/telatin/cleanup](https://github.com/telatin/cleanup).

Functional profiling of the samples has been performed using the Humann 3.0 package from the Biobackery suite (McIver 2018; Beghini 2021), which was run storing the intermediate taxonomic annotation provided by Metaphlan 3.0.

The functional profile of each sample i.e. `Genefamilies and Pathways` were joined using the utility script [human_join_tables](https://github.com/biobakery/humann#humann_join_tables) into the respective summary files (i.e. Genefamilies.tsv and pathabundance.tsv).

In-house script (`./scripts/extract_genefamilies.py and ./scripts/extract_pathabundance.py`) was used to estimate the top N Genefamilies/pathways by filtering the taxa level contribution and `UNMAPPED/UNINTEGRATED` from the summary files. The scripts can be found here [Humann3_manipulator](https://github.com/quadram-institute-bioscience/gmhscripts/tree/main/tasks/Humann3_manipulator).

A QC plot and the top N genefamilies/pathways abundance across the samples was visualized. The Rscript to generate the plots can be found here [coming soon]

Reports of the results have been generated using MultiQC (Ewels 2016).
All the tools have been retrieved from the BioConda (Grüning 2018) repository. 

## References


* Telatin A, Fariselli P, Birolo G. **SeqFu: A Suite of Utilities for the Robust and Reproducible Manipulation of Sequence Files**. Bioengineering (Basel, Switzerland). 2021 May;8(5). DOI: 10.3390/bioengineering8050059. PMID: 34066939
* Chen S, Zhou Y, Chen Y, Gu J. **fastp: an ultra-fast all-in-one FASTQ preprocessor**. Bioinformatics (Oxford, England). 2018 Sep;34(17):i884-i890. DOI: 10.1093/bioinformatics/bty560. PMID: 30423086; PMCID: PMC6129281.
* Wood DE, Lu J, Langmead B. **Improved metagenomic analysis with Kraken** 2. Genome Biology. 2019 Nov;20(1):257. DOI: 10.1186/s13059-019-1891-0. PMID: 31779668; PMCID: PMC6883579. 
* Ewels P, Magnusson M, Lundin S, Käller M. **MultiQC: summarize analysis results for multiple tools and samples in a single report**. Bioinformatics (Oxford, England). 2016 Oct;32(19):3047-3048. DOI: 10.1093/bioinformatics/btw354. PMID: 27312411; PMCID: PMC5039924. 
* Grüning B, Dale R, Sjödin A, et al. Bioconda: sustainable and comprehensive software distribution for the life sciences. Nature Methods. 2018 Jul;15(7):475-476. DOI: 10.1038/s41592-018-0046-7. PMID: 29967506. 
*  McIver LJ, Abu-Ali G, Franzosa EA, et al. **bioBakery: a meta'omic analysis environment**. Bioinformatics (Oxford, England). 2018 Apr;34(7):1235-1237. DOI: 10.1093/bioinformatics/btx754. PMID: 29194469; PMCID: PMC6030947. 
* Beghini F, McIver LJ, Blanco-Míguez A, et al. **Integrating taxonomic, functional, and strain-level profiling of diverse microbial communities with bioBakery 3**. Elife. 2021 May;10. DOI: 10.7554/elife.65088. PMID: 33944776; PMCID: PMC8096432. 