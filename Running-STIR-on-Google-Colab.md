## Running STIR on Google Colab

As STIR is on conda-forge, the following should work. See https://pypi.org/project/condacolab/ for more information.

First cell (run this and wait till the kernel restarts)
```python
!pip install -q condacolab
import install_miniforge
install_miniforge.install()
```
Second cell
```python
!mamba install conda-forge::stir
import stir
```
If you see an error on pinning, please check https://github.com/conda-incubator/condacolab/issues/74