Here we provide example commands for analyzing the existing [annotations available on our website](https://github.com/maxwellsh/DIGDriver/wiki/02:-Data-files#annotation-files). For the examples, we assume you have downloaded the annotation files, the `Pancan_SNV_MNV_INDEL.Pretrained.h5` mutation map and the Dig mutation file `Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz` for the ICGC portion of the PCAWG data from our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/) and that all files are in the same directory.

All these commands can be run on other mutation datasets simply by changing `Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz` to the Dig mutation file of your choice and replacing `Pancan_SNV_MNV_INDEL.Pretrained.h5` with the mutation map model of the corresponding cancer.

## Gene driver model
```
DigDriver.py geneDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    --outdir . \
    --outpfx Pancan_SNV_MNV_INDEL.genes 
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.genes.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

## Interval driver model

The following noncoding elements are available as pretrained interval annotations:

| Description  | Name of element model (`pretrain_key`) |
| ------------- | ------------- |
| All PCAWG noncoding elements analyzed in Rheinbay et al. 2020 Nature  | `PCAWG_all_elts`  |
| All multi-exonic 5' UTRs with their splice regions | `utr5_w_splice`  |
| The TP53 canonical 5'UTR with its splice regions | `TP53_5UTR` |
| Missense mutations with CADD score<15 in genes in the MSK 230 IMPACT panel | `CADD_15_missense_MSK230` | 

#### PCAWG noncoding regulatory elements
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    PCAWG_all_elts \
    --f-bed grch37.PCAWG_noncoding.bed \
    --outpfx Pancan_SNV_MNV_INDEL.PCAWG_elts \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.PCAWG_elts.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Multi-exonic 5' UTRs and their splice regions
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    utr5_w_splice \
    --f-bed grch37.canonical_5utr_with_splice.bed \
    --outpfx Pancan_SNV_MNV_INDEL.5utr \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.5utr.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Canonical TP53 exon 1 of 5' UTR with splice donor region
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    TP53_5UTR \
    --f-bed grch37.TP53_5UTR_exon1.bed \
    --outpfx Pancan_SNV_MNV_INDEL.TP53_5utr \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.TP53_5utr.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

## Mutation driver model

The following noncoding elements are available as pretrained mutation annotations:

| Description  | Name of element model (`pretrain_key`) |
| ------------- | ------------- |
| All canonical splice sites from SpliceAI (with delta score >0.2) | `spliceAI_canonical`  |
| All cryptic splice sites from SpliceAI (with delta score >0.2) | `spliceAI_cryptic_all`  |
| Noncoding cryptic splice sites from SpliceAI (with delta score >0.2) | `spliceAI_cryptic_noncoding` |
| Coding cryptic splice sites from SpliceAI (with delta score >0.2) | `spliceAI_cryptic_coding` |
| Activating oncogenic mutations from the Cancer Genome Interpreter | `cgi_activating_snvs` |
| Missense SNVs with CADD score<15 in MSK 230 IMPACT panel genes | `CADD_15_missense_MSK230` |

#### Canonical splice sites
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    spliceAI_canonical \
    --f-sites grch37.spliceAI_CANONICAL.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.splice_canonical \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.splice_canonical.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Cryptic splice sites (all)
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    spliceAI_cryptic_all \
    --f-sites grch37.spliceAI_CRYPTIC.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.splice_cryptic \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.splice_cryptic.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Cryptic splice sites (noncoding)
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    spliceAI_cryptic_noncoding \
    --f-sites grch37.spliceAI_CRYPTIC.noncoding.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.splice_cryptic.noncoding \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.splice_cryptic.noncoding.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Cryptic splice sites (coding)
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    spliceAI_cryptic_coding \
    --f-sites grch37.spliceAI_CRYPTIC.coding.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.splice_cryptic.coding \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.splice_cryptic.coding.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Activating oncogenic mutations
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    cgi_activating_snvs \
    --f-sites grch37.CGI_activating_snvs.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.activating.coding \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.activating.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).

#### Missense SNVs with CADD phred score <15
```
DigDriver.py elementDriver \
    Pancan_SNV_MNV_INDEL.ICGC.annot.txt.gz \
    Pancan_SNV_MNV_INDEL.Pretrained.h5 \
    CADD_15_missense_MSK230 \
    --f-sites grch37.missense_CADD_15.txt.gz \
    --outpfx Pancan_SNV_MNV_INDEL.missense \
    --outdir .
```
The results will be saved in a text file named `Pancan_SNV_MNV_INDEL.activating.results.txt`. The output from this exact command is available as an example on our [data portal](http://cb.csail.mit.edu/cb/DIG/downloads/examples/PCAWG_ICGC_subset/).