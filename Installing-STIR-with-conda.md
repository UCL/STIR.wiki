# Installing STIR with conda

Users of conda (Anaconda, miniconda etc) can install STIR without compilation:

    conda create --name stirenv -c conda-forge stir matplotlib
    conda activate stirenv

It is recommended to add other packages that you will need at the time of creating the conda environment, as this gives conda the best opportunity to resolve versions.

This should work on Linux, MacOS and Windows. Check current status in [the relevant
issue](https://github.com/conda-forge/stir-feedstock/issues/9)

For more details, check the [STIR feedstock](https://github.com/conda-forge/stir-feedstock).