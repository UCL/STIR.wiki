# Installing STIR with conda

User's of conda (Anaconda, miniconda etc) can install STIR without
compilation:

    conda config --add channels conda-forge
    conda config --set channel_priority strict conda install stir

This should work on Linux and Windows. A MacOS package is still pending
end 2020, check current status in [the relevant
issue](https://github.com/conda-forge/stir-feedstock/issues/9)

For more details, check the [STIR
feedstock](https://github.com/conda-forge/stir-feedstock).