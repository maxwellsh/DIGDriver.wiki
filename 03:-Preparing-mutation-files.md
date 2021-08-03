Dig requires mutation files to be formatted in a specific way. Here we provide details on mutation sets already available in Dig format and instructions for formatting new mutation sets into Dig mutation files.

# Existing Dig mutation files:
Mutations in Dig format are available for download from our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/) for the following cohorts:
* 39 cancer types from the ICGC portion of PCAWG.
* 29 cancer types from Dietlein et al. 2019 Nat Genet.
* 10 cancer types of combined whole-exome and targeted sequencing samples from Sherman et al. 2021. 

## A note on the full PCAWG cohort
The TCGA portion of the PCAWG dataset is available only to approved researchers, so unfortunately, we cannot release mutation files in Dig format for the entire PCAWG dataset. Instead, we provide instruction and scripts on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/mutation_files/PCAWG/ICGC_and_TCGA/) for generating Dig-formatted mutation files for the entire PCAWG cohort for researchers with approved access.
* Instructions are available in this [README.txt](http://cb.csail.mit.edu/cb/DIG/downloads/mutation_files/PCAWG/ICGC_and_TCGA/README.txt).

# Instructions for creating a Dig Mutation File
Here we provide step-by-step instructions for constructing a Dig-formatted mutation file. For clarity, a worked example is provided below.

You will need the following files from our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/dig_data_files/):
* `hg19.fasta` or an equivalent hg19 reference fasta file.

### Step 1: Format mutations as a *zero-indexed* bed file with the following six columns:
CHROM | START *(0-indexed)* | END *(0-indexed)* | REF | ALT | SAMPLE 
 --- | --- | --- | --- | --- | --- 

**NOTE: The bed file must not include a header!** 

Column descriptions:
* CHROM: Chromosome number in GRCh37 format (e.g., Chromosome 1 = 1).
* START: **Zero-indexed** start position of the mutation (see below for additional information).
* END: **Zero-indexed** end position.
* REF: Reference nucleotide in the human reference genome.
* ALT: The mutation.
* SAMPLE: unique identifier for the sample in which the mutation occurred.

### Step 2: Use Dig to annotate the mutation bed file created in step 1

Run `DigPreprocess.py annotMutationFile <PATH/TO/BED> <PATH/TO/HG19.FASTA> <OUTPUT/FILE/NAME>`

This will create a header-less file with the following columns: 
 CHROM | START | END | REF | ALT | SAMPLE | GENE | ANNOT | MUT_TYPE | CONTEXT
 --- | --- | --- | --- | --- | --- | --- | --- | --- | ---

Column descriptions:
* CHROM, START, END, REF, ALT, SAMPLE: as above.
* GENE: the name of the gene, if any, in which the mutation occurs.
* ANNOT: Predicted coding function of the mutation (synonymous, missense, nonsense, essential splice, INDEL, noncoding).
* MUT_TYPE: description of the mutation (e.g., C>T, INDEL_831_832_delfrshift, Noncoding_INDEL).
* CONTEXT: trinucleotide context of SNVs (`.` for indels).

This file is now in Dig mutation format! It can be supplied as input to any `DigDriver.py` method.

## A note on zero-indexing
The specification of a bed file requires that it be zero-indexed. This means that 1) the first basepair of a chromosome is assigned position 0 and 2) genomic intervals are *inclusive* of the start position but *exclusive* of the end position.

To convert a 1-indexed genomic interval (e.g. from a VCF or MAF file), subtract 1 from the start position and leave the end position unchanged.

**Example**: the 1-indexed position 1:871158 is encoded by the zero-indexed interval 1:871157-871158

### Further details on indels
**Deletions**:
* By convention, somatic deletions have `ALT` nucleotide defined as `-`
* The first position of the interval should be the *first* position that is deleted (in zero-indexed coordinates).
* The final position of the interval should be the final position that is deleted + 1 (in zero-indexed coordinates).

**Insertions**:
* By convention, somatic insertions have `REF` nucleotide defined as `-`
* The first position of the interval should be the *first* position that is changed relative to the reference genome (in zero-indexed coordinates).
* The final position of the interval should be the start position + 1.

# A worked example

Suppose we have the following Mutation Annotation File (MAF) encoding four somatic mutations (MAFs are 1-indexed)
```
Hugo_Symbol    Chromosome    Start_position    End_position    ...    Reference_Allele    Tumor_Seq_Allele1    Tumor_Seq_Allele2    ...    Donor_ID
    Unknown             1             10507           10507                          C                    C                    A                 S1
    Unknown             1             10514           10514                          G                    G                    A                 S2
    Unknown             1             10529           10529                          T                    T                    -                 S3
    Unknown             1             10547           10548                          -                    -                    G                 S4
```
or the equivalent VCF (VCFs are 1-indexed)
```
#CHROM    POS    ID    REF    ALT   QUAL    FILTER    INFO
     1    10507  S1      C      A      .         .       .
     1    10514  S2      G      A      .         .       .
     1    10528  S3     CT      C      .         .       .
     1    10547  S4      T     TG      .         .       .
```
Then the equivalent six column bed file is:
```
1    10506    10507  S1      C      A      S1
1    10513    10514  S2      G      A      S2
1    10528    10529  S3      T      -      S3
1    10547    10548  S4      -      G      S4
```
Annotating this six column bed file with `DigPreprocess.py annotMutationFile` will yield the following Dig Mutation File:
```
1    10506    10507  S1      C      A      S1    .    Noncoding    C>A              CCT
1    10513    10514  S2      G      A      S2    .    Noncoding    G>A              AGA
1    10528    10529  S3      T      -      S3    .    INDEL        Noncoding_INDEL    .
1    10547    10548  S4      -      G      S4    .    INDEL        Noncoding_INDEL    .
```