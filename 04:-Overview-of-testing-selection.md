DigDriver offers several methods for testing sets of mutations across the genome for positive selection. 
* [Gene driver model](https://github.com/maxwellsh/DIGDriver/wiki/04:-Overview-of-testing-selection#Gene-driver-model): analyzes coding sequence for a burden of observed mutations.
* [Interval driver model](https://github.com/maxwellsh/DIGDriver/wiki/04:-Overview-of-testing-selection#Interval-driver-model): analyzes sets of intervals for a burden of observed mutations.
* [Mutation driver model](https://github.com/maxwellsh/DIGDriver/wiki/04:-Overview-of-testing-selection#Mutation-driver-model): analyzes sets of possible SNVs for a burden of observed SNVs.

Below we provide an overview of each of these methods including a description of the output files. In the following three pages, we then provide examples of using these methods to test sets of mutations using 1) existing annotations available on our data portal and 2) user-defined annotations.

## Gene driver model
`DigDriver.py geneDriver` Analyzes 19,210 autosomal genes for burdens of mutations in the following categories: synonymous SNVs, missense SNVs, nonsense (stop-gained) SNVs, canonical splice SNVs, truncating SNVs (nonsense & canonical splice), nonsynonymous SNVs (missense, nonsense, & canonical splice), and indels. A P-value for loss-of-function mutations is also estimated by combining P-values for truncating SNVs and indels via Fisher's method. The recommended way to run the method is
```
DigDriver.py geneDriver\
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MAP/MODEL> \
    --outdir <PATH/TO/OUTPUT/DIR> \
    --outpfx <Output file prefix> 
```
This will create an output file in the specified output directory with the name `<Output file prefix>.results.txt` with the following columns:
```
GENE: Name of the gene
CHROM: chromosome number
GENE_LENGTH: Length of gene's coding sequence
R_SIZE: total size of kilobase-scale regions that gene overlaps
R_OBS: total number of mutations in the kilobase-scale regions that the gene overlaps
R_INDEL: same as R_OBS
MU: expected mutation rate in the kilobase-scale regions that the gene overlaps
SIGMA: standard deviation of mutation rate in the kilobase-scale regions that the gene overlaps
ALPHA: shape parameter for DigDriver's gamma distribution
THETA: scale parameter for DigDriver's gamma distribution
MU_INDEL: same as MU
SIGMA_INDEL: same as SIGMA
ALPHA_INDEL: same as ALPHA
THETA_INDEL: same as THETA
FLAG: TRUE only if any kilobase-scale regions overlapped by gene are <50% uniquely mappable or in the top 99.99th percentile of mutation rate.
Pi_SYN: probability of synonymous SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_MIS: probability of missense SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_NONS: probability of missense SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_SPL: probability of canonical splice SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_TRUNC: probability of truncating SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_NONSYN: probability of nonsynonymous SNVs in the gene (model parameter; NOT A P-VALUE)
Pi_INDEL: probability of an indel in the gene
OBS_SYN: number of observed synonymous SNVs
OBS_MIS: number of observed missense SNVs
OBS_NONS: number of observed nonsense SNVs
OBS_SPL: number of observed canonical splice SNVs
OBS_INDEL: number of observed indels
OBS_TRUNC: number of observed truncating SNVs observed
OBS_NONSYN: number of nonsynonymous SNVs observserd
N_SAMP_SYN: number of samples carrying a synonymous SNV
N_SAMP_MIS: number of samples carrying a missense SNV
N_SAMP_NONS: number of samples carrying a nonsense SNV
N_SAMP_SPL: number of samples carrying a canonical splice SNV
N_SAMP_TRUNC: number of samples carrying a truncating SNV
N_SAMP_NONSYN: number of samples carrying a nonsynonymous SNV
N_SAMP_INDEL: number of samples carrying a indel
EXP_SYN: expected number of synonymous SNVs
EXP_MIS: expected number of missense SNVs
EXP_NONS: expected number of nonsense SNVs
EXP_SPL: expected number of canonical splice SNVs
EXP_TRUNC: expected number of truncating SNVs
EXP_NONSYN: expected number of nonsynonymous SNVs
PVAL_SYN_BURDEN: P-value of synonymous SNV burden
PVAL_MIS_BURDEN: P-value of missense SNV burden
PVAL_NONS_BURDEN: P-value of nonsense SNV burden
PVAL_SPL_BURDEN: P-value of canonical splice SNV burden
PVAL_TRUNC_BURDEN: P-value of truncating SNV burden
PVAL_NONSYN_BURDEN: P-value of nonsynonymous SNV burden
PVAL_SYN_BURDEN_SAMPLE: P-value of sample burden based on synonymous SNVs
PVAL_MIS_BURDEN_SAMPLE: P-value of sample burden based on missense SNVs
PVAL_NONS_BURDEN_SAMPLE: P-value of sample burden based on nonsense SNVs
PVAL_SPL_BURDEN_SAMPLE: P-value of sample burden based on canonical splice SNVs
PVAL_TRUNC_BURDEN_SAMPLE: P-value of sample burden based on truncating SNVs
PVAL_NONSYN_BURDEN_SAMPLE: P-value of sample burden based on nonsynonymous mutations
EXP_INDEL: Expected number of indels
PVAL_INDEL_BURDEN: P-value of indel burden
PVAL_LOF_BURDEN: P-value of loss-of-function burden
```

## Interval driver model
`DigDriver.py elementDriver --f-bed <PATH/TO/BED/FILE>` is used to analyze annotations composed of sets of genomic intervals defined as an annotation in a bed12 file. The format and requirements for the bed12 file are described [here](https://github.com/maxwellsh/DIGDriver/wiki/06:-Analyzing-new-interval-sets). A P-value is calculated for SNVs and indels both separately and together for each set of intervals.

The recommended way to run the method is
```
DigDriver.py elementDriver\
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MAP/MODEL> \
    <Name of the element model> \
    --f-bed </PATH/TO/BED12/FILE/OF/INTERVALS>
    --outdir <PATH/TO/OUTPUT/DIR> \
    --outpfx <Output file prefix> 
```
This will create an output file in the specified output directory with the name `<Output file prefix>.results.txt` with the following columns:
```
ELT: name of element (set of intervals) from bed12 file
ELT_SIZE: size of element in base-pairs
FLAG: TRUE only if any kilobase-scale regions overlapped by element are <50% uniquely mappable or in the top 99.99th percentile of mutation rate.
R_SIZE: total size of kilobase-scale regions that element overlaps
R_OBS: total number of mutations in the kilobase-scale regions that the element overlaps
R_INDEL: same as R_OBS
MU: expected mutation rate in the kilobase-scale regions that the element overlaps
SIGMA: standard deviation of mutation rate in the kilobase-scale regions that the element overlaps
ALPHA: shape parameter for DigDriver's gamma distribution
THETA: scale parameter for DigDriver's gamma distribution
MU_INDEL: same as MU
SIGMA_INDEL: same as SIGMA
ALPHA_INDEL: same as ALPHA
THETA_INDEL: same as THETA
Pi_SUM: probability of SNVs in the element (model parameter; NOT A P-VALUE)
Pi_INDEL: probability of indels in the element (model parameter; NOT A P-VALUE)
OBS_SAMPLES: number of samples with a mutation observed in the element
OBS_SNV: number of SNVs observed in the element
OBS_INDEL: number of indels observed in the element
EXP_SNV: number of SNVs expected in the element
PVAL_SNV_BURDEN: P-value of the SNV burden in the element
PVAL_SAMPLE_BURDEN: P-value of the sample burden based on mutations in the element
EXP_INDEL: number of indels expected in the element
PVAL_INDEL_BURDEN: P-value of the indel burden in the element
PVAL_MUT_BURDEN: P-value of the combined SNV & indel burden in the element
```

## Mutation driver model
`DigDriver.py elementDriver --f-sites <PATH/TO/SITES/FILE>` is used to analyze annotations composed of sets of possible mutations defined in a Dig mutation file. The format and requirements for the Dig mutation file are described [here](https://github.com/maxwellsh/wiki/DIGDriver/wiki/07:-Analyzing-new-mutation-sets). A P-value is calculated for the number of observed SNVs compared to the number expected.

The recommended way to run the method is
```
DigDriver.py elementDriver\
    <PATH/TO/MUTATION/FILE> \
    <PATH/TO/MUTATION/MAP/MODEL> \
    <Name of the element model> \
    --f-sites </PATH/TO/SITES/FILE>
    --outdir <PATH/TO/OUTPUT/DIR> \
    --outpfx <Output file prefix> 
```
This will create an output file in the specified output directory with the name `<Output file prefix>.results.txt` with the following columns:
```
ELT: name of element (set of intervals) from bed12 file
R_OBS: total number of mutations in the kilobase-scale regions that the element overlaps
MU: expected mutation rate in the kilobase-scale regions that the element overlaps
SIGMA: standard deviation of mutation rate in the kilobase-scale regions that the element overlaps
ALPHA: shape parameter for DigDriver's gamma distribution
THETA: scale parameter for DigDriver's gamma distribution
Pi_SUM: probability of SNVs in the element (model parameter; NOT A P-VALUE)
OBS_SAMPLES: number of samples with an SNV observed in the element
OBS_SNV: number of SNVs observed in the element
EXP_SNV: number of SNVs expected in the element
PVAL_SNV_BURDEN: P-value of the SNV burden in the element
PVAL_SAMPLE_BURDEN: P-value of the sample burden based on mutations in the element
```