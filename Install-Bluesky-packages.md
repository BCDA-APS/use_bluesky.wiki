Shell scripts (bash) to install bluesky packages.
Also short tests for key packages.
Probably need a different recipe for jupyter notebooks.

revision: 2020-01-30

## definitions

```bash
# miniconda is faster than anaconda
# it has fewer packages in base environment
source /APSshare/miniconda/x86_64/bin/activate

export CONDA_ENVIRONMENT=bluesky_2020_1
```

## installation

test EPICS PV: `S:SRcurrentAI` (APS Storage Ring Current)

### conda environment

```bash
# note: problems when using python 3.8, drop to 3.7 for now
conda create -n ${CONDA_ENVIRONMENT} -y \
    python=3.7 ipython jupyter pymongo pygobject psutil

conda activate ${CONDA_ENVIRONMENT}
```

### EPICS packages

```bash
# epicscorelibs is EPICS 7.0.3 and it works.  Period.
conda install -y -c conda-forge epicscorelibs pyEpics
python -c "import epics; print(epics.caget('S:SRcurrentAI'))"
```

### Bluesky packages

```bash
conda install -y \
    -c defaults -c conda-forge -c nsls2forge -c aps-anl-tag \
    bluesky databroker event-model ophyd hklpy \
    pyRestTable stdlogpj apstools
python -c "import ophyd; sr = ophyd.EpicsSignal('S:SRcurrentAI', name='sr'); print(sr.value)"
```

### specific package updates

```bash
# ophyd 1.4.0rc4 has configurable timeout patch, use 10 s
pip install ophyd==1.4.0rc4
python -c "import ophyd; sr = ophyd.EpicsSignal('S:SRcurrentAI', name='sr'); print(sr.value)"
```

## remove/reset

In case you want to remove (for reinstall)

```bash
conda deactivate
conda env remove -n ${CONDA_ENVIRONMENT}
```