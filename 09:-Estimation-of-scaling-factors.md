The key to well-calibrated P-values is Dig's use of a scaling factor that updates the pretrained mutation map model to match the target somatic mutation set from the cancer cohort of interest. Intuitively, the scaling factor accounts for any sample size differences between the dataset used to train the mutation map initially and the target dataset to which the map will be applied.

**IMPORTANT**: The mutation map model and the target dataset should be for the same cancer.

# Default behavior
By default, all of DigDriver's methods will automatically infer the SNV scaling factor by comparing the number of synonymous SNVs observed in coding sequence to the number expected under the model and will infer the indel scaling factor by comparing the number of observed indels to the number expected in non-CGC genes. Nothing is required of the user.

This generally results in well-calibrated P-values _so long as_ synonymous mutations are available for genes genome-wide in the target dataset. See below if this is not the case for your dataset.

## A more conservative scaling factor
When the target dataset is whole genome sequenced, you may opt for a slightly more conservative scaling factor that compares the number of mutations observed genome-wide to the number expected under the map. To do so, use the following flag for any DigDriver method.
```
--scale-type genome
```

# Manually setting
The scaling factors for SNVs and indels may be set manually using the flags
```
--scale-factor-manual:       float (for SNVs)
--scale-factor-indel-manual: float (for indels)
```
**IMPORTANT**: If you set one scaling factor manually, _you must_ set the other manually as well.

## Reasons to set scaling factors manually
* Synonymous mutations are not available for all genes in the genome in your dataset
* Changing the sensitivity and specificity of the models.
* P-values for the dataset are not well calibrated under Dig's default behavior.

## An example of estimating a scaling factor manually
A principled way to estimate a scaling factor is to analyze a set of element that you believe are under neutral selection using the following steps:
1. Pretraining a DigDriver model for those elements using the mutation map for the appropriate cancer type (elements can specified as interval sets or possible SNVs). Note: this is a convenient way to determine the number of mutations expected in the elements under the 
2. Run the appropriate DigDriver method to analyze those elements in your target dataset using the pretrained model. Note: this is just a convenient way to count the number of observed mutations in the elements in the target dataset
3. Estimate the scaling factor as `observed / expected`. Example below with code.

As a concrete example, the following code estimates the SNV scaling factor for the bladder cancer megacohort `Bladder_SNV.DEDUP.no_hypermut.annot.txt.gz` (available on the data portal) based on missense mutations with CADD phred score <15 in genes from the MSK IMPACT 230 targeted sequencing panel.
* Step 1: The pretrained model for this set of mutations is already available for all mutation maps under the annotation name `CADD_15_missense`.
* Step 2: We assume the default pretrained model has been run on the mutation file for the bladder cohort. An example command is
```
DigDriver.py elementDriver \
    Bladder_SNV.DEDUP.no_hypermut.annot.txt.gz \
    Bladder-TCC_SNV_MNV_INDEL.Pretrained.h5 \
    CADD_15_missense \
    --f-sites grch37.missense_CADD_15.txt.gz \
    --outpfx Bladder_PCAWG.CADD_15_missense \
    --outdir .
```
* Step 3: In an interactive python terminal:
```
>>> import pandas as pd
>>> df_pre = pd.read_hdf("Bladder-TCC_SNV.Pretrained.h5", 'CADD_15_missense')  ## Load the pretrained model
>>> exp_snv = (df_pre.MU * df_pre.P_SUM).sum()  ## estimate the expected number of SNVs 
>>> # exp_indel = (df_pre.MU_INDEL * df_pre.P_INDEL).sum()  ## expected indels (not necessary here b/c SNV only model)
>>> df_mis = pd.read_table("Bladder_SNV.CADD_15_missense.results.txt")
>>> obs_snv = df_mis.OBS_SNV.sum()  ## Get the number of observed SNVs
>>> scaling_factor = obs_snv / exp_snv  ## estimate the scaling factor.
```

## Evaluating the calibration of a model
The easiest way to evaluate the calibration of a model is to look at at a Q-Q plot of the P-values. Dig can create a Q-Q plot of any P-value column from it's results table using `DIGDriver.sequence_model.gp_tools.plot_qq_log`. For example, to evaluate the calibration of indel P-values for multi-exonic 5' UTRs, run
```
>>> from DIGDriver.sequence_model import gp_tools
>>> df = pd.read_table(<PATH/TO/RESULTS>)
>>> gp_tools.plot_qq_log(df.PVAL_INDEL_BURDEN)
```
A well-calibrated Q-Q plot will have most P-values falling along the X=Y line, except at the far right side where elements that violate distribution may occur.

# Questions?
Correct estimation of the scaling factor is critical. If you have a question, please see our [Getting Help](https://github.com/maxwellsh/DIGDriver/wiki/12:-Getting-help) page.