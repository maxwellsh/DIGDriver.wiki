# Required data files
DigDriver requires three data files as input:
* A mutation map model
* A set of annotations to test for positive selection
* Somatic mutations (SNVs & indels) from a cancer cohort

## Mutation map models
Mutation map models for 37 types of cancer are available on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/mutation_maps/). The mutation maps were pretrained using cancer cohorts from PCAWG.
* These maps can be visually browsed on our [web browser](https://resgen.io/maxsh/Cancer_Mutation_Maps/views).
* Don't see your cancer among the existing mutation maps? See [Training a new mutation map](https://github.com/maxwellsh/DIGDriver/wiki/11:-Training-a-new-mutation-map). 

## Annotation files
An annotation file specifies the genomic intervals or specific mutations to test for positive selection. They can be specified in two formats:
1. A [bed12](https://bedtools.readthedocs.io/en/latest/content/general-usage.html) file specifying contiguous or non-contiguous genomic intervals.
    * Full details are provided [here](https://github.com/maxwellsh/DIGDriver/wiki/06:-Analyzing-new-interval-sets).
2. A mutation file in Dig format specifying specific sets of SNVs to consider.
    * Full details are provided [here](https://github.com/maxwellsh/DIGDriver/wiki/07:-Analyzing-new-mutation-sets).

A number of annotation files are available through our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/annotions/) including:
* All noncoding elements considered by [Rheinbay et al. 2020 Nature](https://www.nature.com/articles/s41586-020-1965-x)
* Multi-exonic canonical 5' UTRs and their splice regions.
* Canonical splice SNVs.
* Cryptic splice SNVs from [spliceAI](https://www.sciencedirect.com/science/article/pii/S0092867418316295?via%3Dihub) (altogether and stratified into intronic or coding).
* Known activating SNVs in oncogenes from the [Cancer Genome Interpreter](https://www.cancergenomeinterpreter.org/home).

## Mutation files
DigDriver takes mutations (SNVs and indels) formatted in a specific way. This format is described in detail [here](https://github.com/maxwellsh/DIGDriver/wiki/03:-Preparing-mutation-files).

Mutation files in Dig format are available on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/mutation_files/) for the following cohorts:
* The ICGC subset of PCAWG.
    * We provide instructions and scripts for creating mutation files for the full cohort for researchers with approved access the TCGA subset.
* Cancer cohorts from [Dietlein et al. 2019 Nat Genet](https://www.nature.com/articles/s41588-019-0572-y).
* Combined cohorts of whole-exome and targeted sequenced samples from 10 solid tumor types (see Sherman et al. 2021 for details). 

# Optional files

## Files for analyzing user-defined annotations
The following files are not required to analyze annotations that are available through our website. However, they are required to analyze newly defined annotations. They are provided through our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/dig_data_files/).
* `element_data.h5`: necessary to analyze arbitrary genomic intervals
* `sites_data.h5`: necessary to analyze arbitrary sets of SNVs.
* `hg19.fasta`: a FASTA file of the hg19 reference genome.
    * An existing copy of the reference genome will work fine, but **it must be in hg19 format** not in GRCh37 format.