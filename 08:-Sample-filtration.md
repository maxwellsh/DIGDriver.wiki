# Built-in filtration
`DigDriver.py geneDriver`, `DigDriver.py elementDriver`, and `DigDriver.py quickDriver` have built-in sample filtration options. By default, the models **will not** apply filtration. Below we describe the options available for each model.

### `DigDriver.py geneDriver`
* `--max-muts-per-sample`: sets the maximum number of _coding_ mutations per sample. We recommend `--max-muts-per-sample 3000`.
* `--max-muts-per-gene-per-sample`: caps the maximum number of coding mutations each sample can contribute per gene. We suggest `--max-muts-per-gene-per-sample 3`.

### `DigDriver.py elementDriver`
* `--max-muts-per-sample`: sets the maximum number of mutations _across all elements_ per sample. There is not a set recommendation; the value will depend on the total size of the elements.
* `--max-muts-per-elt-per-sample`: caps the maximum number of mutations each sample can contribute per element. We suggest `--max-muts-per-elt-per-sample 3`.

### `DigDriver.py quickDriver`
Same options as `DigDriver.py elementDriver`.

# Manual filtration
Since the behavior of the above filtration options may depend on the annotation provided to DigDriver, it may be desirable to apply filters once before running any DigDriver models. This ensures that each model is run over the same set of samples.

This script (LINK) can be used to filter samples based on their number of coding mutations.

Usage:
* Step 1: download the script and place it in the same directory as your Dig mutation files.
* Step 2: Run `python filter_hypermut.py`
This script has the following options
```
--suffix: suffix of Dig mutation files to filter. Set by default to annot.txt
--max-muts-per-sample: maximum number of coding mutations per sample. Samples with more coding mutations will be filtered. Set by default to 3000. 
```