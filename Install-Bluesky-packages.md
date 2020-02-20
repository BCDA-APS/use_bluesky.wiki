Shell scripts (bash) to install bluesky packages.
Also short tests for key packages.

This content is now available in date-stamped scripts, since [installation steps seem to change over time](https://github.com/BCDA-APS/use_bluesky/issues/43).  See the [`/python_installation`](https://github.com/BCDA-APS/use_bluesky/tree/master/python_installation) directory for installation scripts such as [`setup_aps_2020_1.sh`](https://github.com/BCDA-APS/use_bluesky/blob/master/python_installation/setup_aps_2020_1.sh).

2020-02-20, PRJ: The remainder of this page is archived in-place for now.

-------------

Probably need a different recipe for jupyter notebooks.

revision: 2020-02-19

## definitions

```bash
# miniconda is faster than anaconda
# it has fewer packages in base environment
source /APSshare/miniconda/x86_64/bin/activate

export CONDA_ENVIRONMENT=bluesky_2020_1

# APS Storage Ring Current
export TEST_PV="'S:SRcurrentAI'"
```

## installation

### conda environment

```bash
# note: problems when using python 3.8, drop to 3.7 for now
conda create -n ${CONDA_ENVIRONMENT} -y \
    python=3.7 ipython jupyter pymongo psutil

conda activate ${CONDA_ENVIRONMENT}
```

### EPICS packages

```bash
# epicscorelibs is EPICS 7.0.3 and it works.  Period.
conda install -y -c conda-forge epicscorelibs pyEpics
python -c "import epics; print(epics.caget(${TEST_PV}))"
```

### Bluesky packages

```bash
conda install -y \
    -c defaults -c conda-forge -c nsls2forge -c aps-anl-tag -c pydm-tag \
    bluesky databroker event-model ophyd pygobject \
    apstools pyRestTable pvview spec2nexus stdlogpj \
    pydm \
    imagecodecs-lite
conda install hklpy -y -c lightsource2-tag
python -c "import ophyd; pv= ophyd.EpicsSignal(${TEST_PV}, name='pv'); print(pv.value)"
```

### specific package updates

```bash
# ophyd 1.4.0rc4 has configurable timeout patch, use 10 s
pip install ophyd==1.4.0rc4
python -c "import ophyd; pv= ophyd.EpicsSignal(${TEST_PV}, name='pv'); print(pv.value)"

# bluesky 1.6.0rc4 because ___________________ (?)
pip install bluesky==1.6.0rc4
python -c "import gi; gi.require_version('Hkl', '5.0'); from hkl.diffract import E6C"

# incompatibilities installing apstools >1.1.16 from conda or pip
# install most recent release on PyPI, ignoring dependencies
pip install -U apstools --no-deps
```

## remove/reset

In case you want to remove (for reinstall)

```bash
conda deactivate
conda env remove -n ${CONDA_ENVIRONMENT}
```