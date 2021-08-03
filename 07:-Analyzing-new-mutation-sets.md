Here we detail how to define new sets of SNVs and analyze them for a burden of mutations with Dig. The final section provides a worked example using files on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/).

To perform this analysis, you will need the following data files in addition to those [required by Dig](https://github.com/maxwellsh/DIGDriver/wiki/02:-Data-files#required-data-files) (available on our data portal):
* `sites_data.h5`
* `hg19.fasta` (or any other version of the hg19 reference genome)

# Defining sets of SNVs
Sets of mutations are defined using the same format as the [Dig mutation file](https://github.com/maxwellsh/DIGDriver/wiki/03:-Preparing-mutation-files) with an optional 11th column denoting the strand of the mutation.

Notes:
* The `SAMPLE` column (6th column) can be used to group mutations into an element. All mutations with the sample value in the `SAMPLE` column will be analyzed as a single element.
* The `STRAND` column (11th column) can take values +, -, or . (if the strand is unimportant).
* **WARNING**: The mutation driver model should only be used to analyze sets of SNVs!

## Example
The first 20 rows of the mutation set file `grch37.spliceAI_CRYPTIC.txt.gz` are
```
1  69119   69120   C  G  OR4F5       OR4F5  Synonymous  C>G  TCT  +
1  69179   69180   A  T  OR4F5       OR4F5  Synonymous  A>T  GAA  +
1  69191   69192   A  T  OR4F5       OR4F5  Synonymous  A>T  GAA  +
1  69293   69294   A  C  OR4F5       OR4F5  Synonymous  A>C  CAG  +
1  69293   69294   A  G  OR4F5       OR4F5  Synonymous  A>G  CAG  +
1  69293   69294   A  T  OR4F5       OR4F5  Synonymous  A>T  CAG  +
1  69296   69297   C  T  OR4F5       OR4F5  Synonymous  C>T  TCA  +
1  69338   69339   A  G  OR4F5       OR4F5  Synonymous  A>G  AAG  +
1  69341   69342   C  A  OR4F5       OR4F5  Synonymous  C>A  TCA  +
1  69434   69435   A  G  OR4F5       OR4F5  Synonymous  A>G  GAT  +
1  69449   69450   C  T  OR4F5       OR4F5  Synonymous  C>T  GCA  +
1  69590   69591   C  A  OR4F5       OR4F5  Synonymous  C>A  TCG  +
1  69803   69804   A  G  OR4F5       OR4F5  Synonymous  A>G  CAG  +
1  69896   69897   T  A  OR4F5       OR4F5  Synonymous  T>A  CTG  +
1  69935   69936   G  C  OR4F5       OR4F5  Synonymous  G>C  TGA  +
1  135231  135232  C  A  AL627309.1  .      Noncoding   C>A  CCG  -
1  135234  135235  C  A  AL627309.1  .      Noncoding   C>A  ACT  -
1  135235  135236  T  A  AL627309.1  .      Noncoding   T>A  CTG  -
1  135263  135264  C  A  AL627309.1  .      Noncoding   C>A  GCT  -
1  135263  135264  C  G  AL627309.1  .      Noncoding   C>G  GCT  -
```
 All mutation where the six column is `OR4F5` will be analyzed as a single element and mutations where the six column is `AL627309.1` will be analyzed as a second element.

# Analyzing mutation sets

## Step 1: Preprocess the nucleotide contexts of the SNV sets
Dig caches the nucleotide context of each set of SNVs. To do so, run
```
DigPreprocess.py preprocess_element_model \
    </PATH/TO/sites_data.h5> \
    </PATH/TO/ANY/MUTATION/MAP/MODEL> \
    </PATH/TO/hg19.fasta> \
    <Name for annotation> \
    --f-sites <PATH/TO/SNV/SETS/FILE>
```
Notes:
* `</PATH/TO/ANY/MUTATION/MAP/MODEL>`: can be a path to _any_ mutation map model downloaded from our data portal. Dig just needs to grab some constants from it.
* `<Name for annotation>`: a name you supply that Dig will use to identify the information it stores about this annotation. We suggest something descriptive like `known_pLOF_sites`.

**WARNING**: Do not preprocess more than ~100,000 elements at one time. The number of elements in an SNV set file is equal to the total number of unique entries in the sixth column.

## Step 2: Pretrain a neutral mutation model for cancer(s) of interest
Dig estimates the parameters of its neutral mutation model for each annotation. This must be done per cancer. To do so, 
```
DigPretrain.py elementModel \
     <PATH/TO/MUTATION/MAP> \
     <PATH/TO/sites_data.h5> \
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
    --f-sites <PATH/TO/SNV/SETS/FILE> \
    --outdir <PATH/TO/OUTPUT/DIR> \
    --outpfx <Output file prefix> 
```
Notes:
* `<Name for annotation>`: must be the same as in steps 1 and 2.

# A worked example
For this example, we assume you have downloaded the annotation file `grch37.spliceAI_CRYPTIC.txt.gz`, the mutation map model `Pancan_SNV_MNV_INDEL.Pretrained.h5`, the Dig mutation file `Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz` for the ICGC portion of the PCAWG data, `sites_data.h5`, and hg19.fasta` from our data portal and that all files are in the same directory.

## Step 1: Preprocess
```
DigPreprocess.py preprocess_element_model \
    sites_data.h5 \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    hg19.fasta \
    test_cryptic_splice \
    --f-sites grch37.spliceAI_CRYPTIC.txt.gz
``` 

## Step 2: Pretrain
```
DigPretrain.py elementModel \
     Pancan_SNV_MNV_INDEL.Pretrained.h5 \
     sites_data.h5 \
     test_cryptic_splice
```

## Step 3: Analyze burden
```
DigDriver.py elementDriver\
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    test_cryptic_splice \
    --f-sites grch37.spliceAI_CRYPTIC.txt.gz \
    --outdir . \
    --outpfx Pancan_SNV_MNV_INDEL.test_cryptic_splice
```
The output file `Pancan_SNV_MNV_INDEL.test_cryptic_splice.results.txt` should be the same as this [file](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/Pancan_SNV_MNV_INDEL.splice_cryptic.results.txt).