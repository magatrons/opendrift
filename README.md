[![Build Status](https://circleci.com/gh/OpenDrift/opendrift.svg?style=svg)](https://app.circleci.com/pipelines/github/OpenDrift/opendrift)
[![Coverage Status](https://coveralls.io/repos/github/OpenDrift/opendrift/badge.svg?branch=master)](https://coveralls.io/github/OpenDrift/opendrift?branch=master)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.582321.svg)](https://doi.org/10.5281/zenodo.582321)
[![Slack](https://img.shields.io/badge/slack-opendrift-yellow.svg)](https://join.slack.com/t/opendrift-dev/shared_invite/zt-ozansc5h-AzMOOS9jOs~3CBihRR37Lw)
[![PyPI version](https://badge.fury.io/py/opendrift.svg)](https://badge.fury.io/py/opendrift)
[![Anaconda-Server Badge](https://anaconda.org/conda-forge/opendrift/badges/version.svg)](https://anaconda.org/conda-forge/opendrift)

opendrift
=========

![Image](https://github.com/opendrift/opendrift/blob/master/docs/opendrift_logo.png)

OpenDrift is a software for modeling the trajectories and fate of objects or substances drifting in the ocean, or even in the atmosphere.

![OpenDrift animation](https://dl.dropboxusercontent.com/s/u9apyh7ci1mdowg/opendrift.gif?dl=0)

[Documentation and installation instructions can be found here](https://opendrift.github.io/install.html).

Building and running tests
==========================

**With conda** (same as CI, needs [Miniforge](https://conda-forge.org/miniforge/)):

```bash
mamba env create -f environment.yml
conda activate opendrift
pip install --no-deps -e .
```

**Without conda** (use a Python with `tkinter`, like the python.org installer):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --prefer-binary -e . "pytest<8" pytest-cov pytest-benchmark pytest-mpl \
    dask cfgrib pygrib cf_xarray pyTMD python-dotenv bottleneck isodate imageio-ffmpeg \
    "trajan @ git+https://github.com/OpenDrift/trajan.git" \
    "adios_db @ git+https://github.com/NOAA-ORR-ERD/adios_oil_database.git@v1.2.5#subdirectory=adios_db"
ln -s "$(python -c 'import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())')" .venv/bin/ffmpeg
export SSL_CERT_FILE="$(python -m certifi)"
```

`adios_db` 1.2.5 is installed from git because newer versions change some oil test results.

**Run the tests** from the repository root:

```bash
pytest              # main test suite
pytest --run-slow   # also runs slow tests, like CI
```

Some tests are skipped if optional libraries or online data are not available.

Development
===========

We have a [slack-organization open for anyone to join](https://join.slack.com/t/opendrift-dev/shared_invite/zt-ozansc5h-AzMOOS9jOs~3CBihRR37Lw).
