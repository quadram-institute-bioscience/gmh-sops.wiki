## Galaxy Read profiling module 2.0

### Details

Decription: _Read_profiling_wf_2.0_ - Galaxy workflow to perform taxonomic profiling using MetaPhlan2 and Kraken2 and functiona,m profiling using HUMAnN2. The galaxy workflow performs read profiling on paired-read collections in Galaxy. For this, the user needs to manually import reads into Galaxy, which can be easily done via direct import from [IRIDA](http://db.informatics.quadram.ac.uk/irida/login).  

Contact person: Rebecca Ansorge (rebecca.ansorge@quadram.ac.uk)

Source: [Read_profiling_wf_2.0](https://galaxy.quadram.ac.uk/galaxy/u/ansorge/w/readprofilingwf20nohost ) 

### Input

**Paired collection** of shotgun fastq metagenome reads 

### Output

Downloadable **zip-folder** containing:

* kraken2-bracken-sampleX.tsv - re-estimated abundances per sample from kraken2 output 
* kraken2-report-sampleX.tsv - kraken2-report taxonomic per sample X
* kraken2-krona-sampleX.html - krona vizualization of kraken2 taxonomic output per sample X
* metaphlan2-merged.tsv - metaphlan2 relative abundances of taxa containing one column per sample
* genefamily_abundance_rpk_sample_X - humann2 output of reads-per-kilobase (rpk) of gene families per sample
* pathway_abundance_rpk_sample_X - humann2 output of reads-per-kilobase (rpk) of pathways per sample
* pathway_coverage_sample_X - humann2 output of coverage of pathway per sample
* genefamily_abundance_cpm - humann2 output of counts-per-million (compositional) of gene families of all samples (one sample per column)
* pathway_abundance_cpm - humann2 output of counts-per-million (compositional) of pathways of all samples (one sample per column)
* multiQC-report.html 
  1. General Statistics
  1. Species composition: MetaPhlan2 and kraken2-bracken species abundance profiles (bar charts)
  1. Family composition: MetaPhlan2 (bar charts)
  1. Kingdom composition: MetaPhlan2 (bar charts)
  1. Host removal: number of reads matching to host reference
  1. Top 20 most abundant pathways
  1. Fastp results (read qualities)

### Workflow

Workflow description:

1. Pipeline parameters can be modified by user if needed. By default the host reference is 'human' - please adapt this to the correct host reference if needed (see below).  Generally, the workflow **_Read_profiling_wf_2.0_** performs the following steps.

1. Read quality trimming using _**fastp**_: phred Q20, unqualified percent limit 40%, N base limit 5, minimum read length 15, complexity threshold 30%
1. Host read removal with _**Kraken2**_
   1. default database is: human_20200311 (human) - adapt as needed (see below for instructions)
   1. note: for all profiling the host reads were excluded
1. Taxonomic profiling of filtered reads with _**[Kraken2](https://github.com/DerrickWood/kraken2/wiki/Manual)**_: confidence threshold 0.5
   1. database: kraken2_db_20190111
   1. Bayesian Re-estimation of Abundance with Kraken with _**Bracken**_
   1. Visualization or per-sample profiles as a _**Krona**_ diagram (can be explored interactively)
1. Taxonomic profiling of filtered reads with _**[MetaPhlan2](https://github.com/biobakery/biobakery/wiki/metaphlan2)**_ 
   1. database: Chocophlan
   1. Per-sample metaphlan2 outputs are subsequently merged into a single overview table containing all samples which facilitates easier downstream analyses
1. Functional profiling of filtered reads with _**[HUMAnN2](https://github.com/biobakery/biobakery/wiki/humann2)**_ 
   1. nucleotide database: Chocophlan
   1. protein database: Ec-filtered Uniref90
   1. pathway database: MetaCyc
   1. translated alignment with: diamond
   1. Abundance profiles of gene families and pathways in rpk (reads per kilobase) and cpm (counts per million)
1. Creating _**multiQC**_ report to summarize
   1. General Statistics
   1. Species composition: MetaPhlan2 and kraken2-bracken species abundance profiles (bar charts)
   1. Family composition: MetaPhlan2 (bar charts)
   1. Kingdom composition: MetaPhlan2 (bar charts)
   1. Host removal: number of reads matching to host reference
   1. Top 20 most abundant pathways
   1. fastp results (read qualities)

Merge all outputs into downloadable _**zip**_ file

Usage:

1. Get workflow
   * Download [workflow](https://galaxy.quadram.ac.uk/galaxy/u/ansorge/w/readprofilingwf20nohost)
   * Import workflow into your own Galaxy environment

2. Import data
   * from IRIDA the reads are already imported in the correct format (paired collection)
   * from other source of choice

3. Modify the settings if needed

4. Modify host reference if needed

5. Run workflow on imported read collection

6. Explore results within Galaxy or download zip-folder containing all relevant output files 

7. Example of history when running workflow on a collection of 2 samples

8. Example of multiQC report

