Here we detail how to define new sets of intervals and analyze them for a burden of mutations with Dig. The final section provides a worked example using files on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/).

To perform this analysis, you will need the following data files in addition to those [required by Dig](https://github.com/maxwellsh/DIGDriver/wiki/02:-Data-files#required-data-files) (available on our data portal):
* `element_data.h5`
* `hg19.fasta` (or any other version of the hg19 reference genome)

# Defining sets of intervals
Dig accepts sets of intervals defined in [bed12 format](https://bedtools.readthedocs.io/en/latest/content/general-usage.html). This format allows any set of intervals occurring on the same chromosome to be defined as a single annotation. A 12 column bed file has the following columns
```
chrom: chromosome number
start: start position of first interval in set (zero-indexed)
end: end position of final interval in set (zero-indexed)
name: unique name for this set of annotations
score: any non-negative number (we usually use 0)
strand: +, -, or . if no strand
thickStart: same as start (for Dig)
thickEnd: same as end (for Dig)
itemRgb: ignored (we usually set to 0)
blockCount: number of intervals in the set
blockSizes: length of each interval in the set
blockStarts: start position of each interval relative to start (so the first entry is always 0)
```
For example, the set of all _BRAF_ promoters has the bed12 definition
```
7    140482757    140624764    BRAF_prom_grch37    0    -     140482757    140624764    0    3    57,180,261,    0,220,141746,
```

# Analyzing a small number of annotations

## A single interval
A single interval can be rapidly tested in a for a burden of mutations in a single cancer cohort by running:
```
DigDriver.py quickDriver \
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MODEL> \
    <PATH/TO/HG19.FASTA> \
    --region_str chr<CHROM>:<START>-<END>
```

## <100 interval sets
A small number of interval sets (order 10s) can be quickly evaluated in a single cancer cohort by running
```
DigDriver.py quickDriver \
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MODEL> \
    <PATH/TO/HG19.FASTA> \
    --f_elts_bed <PATH/TO/BED12/FILE>
```
where `<PATH/TO/BED12/FILE>` is the path to the bed12 file containing the interval sets.

# Analyzing a large number of annotations
When you need to analyze a large number of interval sets, DigDriver benefits from precomputing certain values that it reuses multiple times. This is especially true when analyzing annotations in multiple cancer cohorts.

## Step 1: Preprocess the nucleotide contexts of the annotations
Dig caches the nucleotide context of each interval. To do so, run
```
DigPreprocess.py preprocess_element_model \
    </PATH/TO/element_data.h5> \
    </PATH/TO/ANY/MUTATION/MAP/MODEL> \
    </PATH/TO/hg19.fasta> \
    <Name for annotation> \
    --f-bed <PATH/TO/BED12/FILE>
```
Notes:
* `</PATH/TO/ANY/MUTATION/MAP/MODEL>`: can be a path to _any_ mutation map model downloaded from our data portal. Dig just needs to grab some constants from it.
* `<Name for annotation>`: a name you supply that Dig will use to identify the information it stores about this annotation. We suggest something descriptive like `known_oncogene_promoters`.

**WARNING**: Do not preprocess more than ~100,000 elements at one time. The h5 data structure that Dig uses becomes inefficient when storing information about so many objects.

## Step 2: Pretrain a neutral mutation model for cancer(s) of interest
Dig estimates the parameters of its neutral mutation model for each annotation. This must be done per cancer. To do so, 
```
DigPretrain.py elementModel \
     <PATH/TO/MUTATION/MAP> \
     <PATH/TO/element_data.h5> \
     <Name for annotation>
```
Notes:
* `<PATH/TO/MUTATION/MAP>`: path to the mutation map for your cancer of interest. You must rerun the above for each cancer you want to analyze (but don't worry, the method should take only 1-2 seconds to run).
* `<Name for annotation>`: must be the same as in step 1

## Step 3: Analyze elements for a burden of mutations
You are now read to analyze each element in the annotation file for a burden of mutations in your mutation dataset by running
```
DigDriver.py elementDriver\
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MAP/MODEL> \
    <Name for annotation> \
    --f-bed <PATH/TO/BED12/FILE> \
    --outdir <PATH/TO/OUTPUT/DIR> \
    --outpfx <Output file prefix> 
```
Notes:
* `<Name for annotation>`: must be the same as in steps 1 and 2.

# A worked example
For this example, we assume you have downloaded the annotation file `grch37.canonical_5utr_with_splice.bed`, the mutation map model `Pancan_SNV_MNV_INDEL.Pretrained.h5`, the Dig mutation file `Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz` for the ICGC portion of the PCAWG data, `element_data.h5`, and `hg19.fasta` from our data portal and that all files are in the same directory.

## Step 1: Preprocess
```
DigPreprocess.py preprocess_element_model \
    element_data.h5 \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    hg19.fasta \
    test_5utrs \
    --f-bed grch37.canonical_5utr_with_splice.bed
``` 

## Step 2: Pretrain
```
DigPretrain.py elementModel \
     Pancan_SNV_MNV_INDEL.Pretrained.h5 \
     element_data.h5 \
     test_5utrs
```

## Step 3: Analyze burden
```
DigDriver.py elementDriver\
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    test_5utrs \
    --f-bed grch37.canonical_5utr_with_splice.bed \
    --outdir . \
    --outpfx Pancan_SNV_MNV_INDEL.test_5utrs
```
The output file `Pancan_SNV_MNV_INDEL.test_5utrs.results.txt` should be the same as this [file](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/Pancan_SNV_MNV_INDEL.5utr.results.txt).