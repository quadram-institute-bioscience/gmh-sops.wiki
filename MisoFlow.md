[![MisoFlow logo](https://raw.githubusercontent.com/quadram-institute-bioscience/gmh-sops/master/docs/miso_banner_small.png)](https://github.com/quadram-institute-bioscience/gmh-sops/blob/master/nullarflow/README.md)

A pipeline for analysis of bacterial isolates. The initial design, resembling 'Nullabor' from the Torstyverse, was nicknamed _NullarFlow_.

## Usage

```
nextflow run misoflow.nf --reads 'reads/*_R{1,2}.fastq.gz' --outdir 'misoflow' --assembler unicyler
```

## Description

Analysis of multiple bacterial isolate sequencing reads. Includes: QC, evaluation of contaminants, de novo assembly, gene prediction, detection of AMR and virulence genes and pangenome detection.
## Output

The pipeline produces a set of output files and an automatic report.
 * 📊 [Example report](http://qi.seq.space/reports/nullarflow/multiqc_report.html)
 * 📁 [Example output directory](http://qi.seq.space/nullarflow/)

## Dependencies
