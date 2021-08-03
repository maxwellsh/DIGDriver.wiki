# Automated installation

DigDriver and all of its dependencies can be automatically installed on OSx and linux systems using using the [conda](https://www.anaconda.com/products/individual) package manager.

We recommend installing DigDriver into a new conda environment by executing
```
conda create --name digdriver -c mutation_density -c bioconda -c conda-forge digdriver
```

This will create a new environment named `digdriver` containing the Dig software and all of its dependencies. To start using Dig, simply activate the environment:
```
conda activate digdriver
```

To install DigDriver and its dependencies into an existing conda environment, activate the environment and execute:
```
conda install digdriver -c mutation_density -c bioconda -c conda-forge
```

Note: The installation may take a few minutes because conda has to find the right versions of all the software. Tired of waiting? Try installing [mamba](https://github.com/mamba-org/mamba) and then rerun the above command replacing `conda` with `mamba`.

# Manual installation

### Requirements:
* Python (3.7+) 
* R (3.5+)
* setuptools (for python)
* r-devtools
* bedtools

### Steps for manual installation
Once all the required software are installed, clone the repository using 
```
git clone https://github.com/AdamYaari/mutation_density.git
```
Enter the directory and execute
```
setup.py install
``` 

### Downloading R dependencies for mutation annotation
Annotating mutation files requires dependencies from [dNdScv](https://github.com/im3sanger/dndscv). Run 
```
library(devtools); install_github("im3sanger/dndscv")
```