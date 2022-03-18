# Metaphlan

MetaPhlAn is a computational tool for profiling the composition of microbial communities (Bacteria, Archaea and Eukaryotes) from metagenomic shotgun sequencing data (i.e. not 16S) with species-level. For further information about installation and run the pipeline click here [Metaphlan3](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-3.0).

### Output Files
Metaphlan produces following output for shortgun metagenomic reads of a sample:
1. [$SAMPLE.bowtie2out.txt](https://github.com/biobakery/biobakery/wiki/metaphlan3#output-files): \
This an intermediate file containing the mapping results to unique sequence markers. Alignments are listed one per line in tab-separated columns of read and reference marker.

2. [$SAMPLE_profile.txt or $SAMPLE__metaphlan_bugs_list.tsv](https://github.com/biobakery/biobakery/wiki/metaphlan3#output-files): \
This is the main output file which we are interested in. This file contains the final computed organism abundances. Organism abundances are listed one clade per line, tab-separated from the clade's percent abundance:

```
#mpa_v30_CHOCOPhlAn_201901
#/opt/software/humann/bin/metaphlan ~/tmp0i7t6gma -x mpa_v30_CHOCOPhlAn_201901 --bowtie2db ~/mpa/mpa_v30_CHOCOPhlAn_201901/ --o ~/$SAMPLE_metaphlan_bugs_list.tsv --input_type fastq --bowtie2out ~/SMAPLE/$SAMPLE_humann_temp/$SAMPLE_metaphlan_bowtie2.txt --nproc 16
#SampleID	Metaphlan_Analysis
#SampleID	$SAMPLE
#clade_name	NCBI_tax_id	relative_abundance	additional_species
k__Bacteria	2	99.9472	
k__Archaea	2157	0.0528	
k__Bacteria|p__Firmicutes	2|1239	76.3641	
k__Bacteria|p__Bacteroidetes	2|976	22.03415	
k__Bacteria|p__Actinobacteria	2|201174	1.46012	
k__Bacteria|p__Proteobacteria	2|1224	0.08884	
k__Archaea|p__Euryarchaeota	2157|28890	0.0528	
k__Bacteria|p__Firmicutes|c__Clostridia	2|1239|186801	69.53105	
k__Bacteria|p__Bacteroidetes|c__Bacteroidia	2|976|200643	22.03415	
k__Bacteria|p__Firmicutes|c__Bacilli	2|1239|91061	4.40339	
k__Bacteria|p__Firmicutes|c__Negativicutes	2|1239|909932	2.3387	
k__Bacteria|p__Actinobacteria|c__Actinobacteria	2|201174|1760	1.02661	
k__Bacteria|p__Actinobacteria|c__Coriobacteriia	2|201174|84998	0.43351	

```
**_clade_name:_** It ranges from taxonomic kingdoms (Bacteria, Archaea, etc.) through species. The taxonomic level of each clade is prefixed to indicate its level: \
`Kingdom: k__`, `Phylum: p__`, `Class: c__`, `Order: o__`, `Family: f__`, `Genus: g__`, `Species: s__`.

For eg: `k__Bacteria|p__Actinobacteria|c__Coriobacteriia`

_**NCBI_tax_id:**_ Indicates the taxonomic id for each species at different taxonomic level. \
For eg: `k__Bacteria|p__Actinobacteria|c__Coriobacteriia	2|201174|84998`

_**relative abundance:**_ Shows the relative abundance of the species at lowest taxonomic level. \
For eg: `k__Bacteria|p__Actinobacteria|c__Coriobacteriia	2|201174|84998	0.43351`. The relative abundance of clade `Class: Coribacteria` in the samples is 0.43351.

Note: Each taxonomic level will sum to 100%; that is, the sum of all kingdom-level clades is 100%, the sum of all genus-level clades (including unclassified) is also 100%, and so forth.

For detailed explanation [refer here.](https://github.com/biobakery/biobakery/wiki/metaphlan3#output-files)

### Combining tables

The script **merge_metaphlan_tables.py** allows to combine MetaPhlAn output from several samples to be merged into one table Bugs (rows) vs Samples (columns) with the table enlisting the relative normalised abundances per sample per bug. [https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-3.0#merging-tables](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-3.0#merging-tables)

**How to run**
```
$ merge_metaphlan_tables.py Sample1_profile.txt Sample2_profile.txt Sample3_profile.txt Sample4_profile.txt > metaphlan_output3.txt output/merged_abundance_table.txt
```
**Output:**

```
#mpa_v30_CHOCOPhlAn_201901
clade_name	NCBI_tax_id	Sample1_profile	Sample2_profile	Sample3_profile	Sample4_profile
k__Archaea	2157	0	0	0.0225	0.0528
k__Archaea|p__Euryarchaeota	2157|28890	0	0	0.0225	0.0528
k__Archaea|p__Euryarchaeota|c__Methanobacteria	2157|28890|183925	0	0	0.0225	0.0528
k__Archaea|p__Euryarchaeota|c__Methanobacteria|o__Methanobacteriales	2157|28890|183925|2158	0	0	0.0225	0.0528
k__Archaea|p__Euryarchaeota|c__Methanobacteria|o__Methanobacteriales|f__Methanobacteriaceae	2157|28890|183925|2158|2159	0	0	0.0225	0.0528
k__Archaea|p__Euryarchaeota|c__Methanobacteria|o__Methanobacteriales|f__Methanobacteriaceae|g__Methanobrevibacter	2157|28890|183925|2158|2159|2172	0	0	0.0225	0.0528
```

# Humann
HUMAnN is a pipeline for profiling the presence/absence and abundance of microbial pathways in a community from metagenomic or metatranscriptomic sequencing data (typically millions of short DNA/RNA reads). This process, referred to as functional profiling, aims to describe the metabolic potential of a microbial community and its members. For further information about the pipeline please refer to [HUMAnN 3.0 User Manual](https://github.com/biobakery/humann#humann-30-user-manual)

Does not use the paired-end reads information for computation. That means paired-end reads are treated as single-end reads of a sample.

### Installation, Databases and Usage
* For initial installation of HUMAnN 3.0: [https://github.com/biobakery/humann#initial-installation](https://github.com/biobakery/humann#initial-installation)
* For downloading and configuring the databases: [https://github.com/biobakery/humann#5-download-the-databases](https://github.com/biobakery/humann#5-download-the-databases)
* For running the pipeline: [https://github.com/biobakery/humann#how-to-run](https://github.com/biobakery/humann#how-to-run)
* Input file formats: [https://github.com/biobakery/humann#main-workflow](https://github.com/biobakery/humann#main-workflow)

**Note: HUManN pipeline works with single read file. Hence, prepare an interleaved fastq file as input from the paired-end reads of a sample.**

### Output files
On successful completion of the pipeline on a metagenomic reads of a sample, it produces three outputs.
1. [Gene Families File](https://github.com/biobakery/humann#1-gene-families-file)
2. [Path Abundance File](https://github.com/biobakery/humann#2-pathway-abundance-file)
3. [Pathway coverage file](https://github.com/biobakery/humann#3-pathway-coverage-file)




