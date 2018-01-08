Welcome to the use_bluesky wiki!

## Beam line GitHub organizations

  Starting to use GitHub organizations to provide version control for beam line configurations.  

  ### Naming convention
  * create a GitHub *organization* with a name like this : `APS-SSS-GGG` 
    * `SSS` : sector, beam line, and station (such as `32IDC`)
    * `GGG` : operating group (such as `MIC` for the XSD/Microscopy group)
  * Within each organization, create a *repository* : `username-ipython`
    * `username` : instrument account, such as `instruser`
    * `ipython` : the text `ipython`

### APS list

mongodb port: 27017

facility | db host | URL for GitHub organization
---- | ---- | ----
bcda | otz | https://github.com/BCDA-APS/use_bluesky
2-BM | arcturus.xray | https://github.com/APS-2BM-MIC/user2bmb-ipython
3-ID | (*tba*) dy.xray | https://github.com/APS-3ID-NRIX/s3ida-ipython <br /> https://github.com/APS-3ID-NRIX/s3blue-ipython
USAXS at 9-ID-C | (*tba*) usaxsserver.xray | (*) https://github.com/APS-USAXS/usaxs-ipython
12-ID-B | eggplant.xray | https://github.com/APS-12IDB-GISAXS/s12idb-ipython
29-ID | groggy.xray | https://github.com/APS-29ID-IEX/29id-ipython <br /> https://github.com/APS-29ID-IEX/29iduser-ipython
32-ID-C | 32idcws.xray  | https://github.com/APS-32IDC-MIC/32idc-ipython

* naming variant since this instrument has moved to several beam lines

### NSLS-II beam line ipython configurations

beamline | ipython repo | docs
-------- | ------------ | ----
CHX | https://github.com/NSLS-II-CHX/ipython_ophyd
CSX | https://github.com/NSLS-II-CSX/xf23id1_profiles
CSX | https://github.com/NSLS-II-CSX/ipython_ophyd
ESM | https://github.com/NSLS-II-ESM/profile_collection
FXI | https://github.com/NSLS-II-FXI/ipython_ophyd
HXN | https://github.com/NSLS-II-HXN/ipython_ophyd
SIX | https://github.com/NSLS-II-SIX/profile_collection
SRX | https://github.com/NSLS-II-SRX/ipython_ophyd
XPD| https://github.com/NSLS-II-XPD/ipython_ophyd | https://xpdacq.github.io

### Other

* PyDM (GUI from SLAC): [repository](https://github.com/slaclab/pydm), [docs](http://slaclab.github.io/pydm/index.html)
  * install/update command: `pip install -U git+https://github.com/slaclab/pydm#egg=pydm`
