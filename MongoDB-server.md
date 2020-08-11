# MongoDB installation

## APS (RedHat)

For the MongoDB server at APS beam lines, use `s100apps.xray.aps.anl.gov`.  

## Debian (Ubuntu, Linux Mint, ...)

For Linux OS using a Debian (or derivative such as Ubuntu or Linux Mint) distribution, follow here.

* NAME="Ubuntu"
* VERSION="19.10 (Eoan Ermine)"
* ID=ubuntu
* ID_LIKE=debian
* PRETTY_NAME="Ubuntu 19.10"
* VERSION_ID="19.10"


https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

* execute all commands as root
* assume mongodb not installed

```
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
apt-get update
apt-get install -y mongodb-org
systemctl start mongod
systemctl enable mongod
```

# Create Databroker _catalog_

1. `mkdir ~/.config/databroker`
1. `cd ~/.config/databroker`
1. `make_catalog.py MongoDb_hostname catalog_name`

The `make_catalog.py`, from this repository, will create the YAML configuration used
by databroker and MongoDB to store data for Bluesky.  It will also try the one-time
setup (see below) to install version sentinels for databroker in the pertinent MongoDB databases.

EXAMPLE

```
bash ~/.config/databroker $ ~/Documents/projects/use_bluesky/admin/make_catalog.yml s100apps.xray.aps.anl.gov 45id_xrf
wrote: 45id_xrf.yml
45id_xrf: installing version sentinels
runs in the catalog: 0
bash ~/.config/databroker $ ~/Documents/projects/use_bluesky/admin/make_catalog.yml s100apps.xray.aps.anl.gov 45id_xrf
wrote: 45id_xrf.yml
45id_xrf: version sentinels already installed
runs in the catalog: 0
bash ~/.config/databroker $ more 45id_xrf.yml
assets:
  class: Registry
  config:
    database: 45id_xrf-resources
    host: s100apps.xray.aps.anl.gov 
    port: 27017
  module: databroker.assets.mongo
description: heavyweight shared database
metadatastore:
  class: MDS
  config:
    database: 45id_xrf-runs
    host: s100apps.xray.aps.anl.gov 
    port: 27017
    timezone: US/Central
  module: databroker.headersource.mongo
```

# Define a databroker instance

Consider the YAML file `~/.config/databroker/45id_xrf.yml`, create a `db` instance with either of these constructors:

    db = databroker.catalog["45id_xrf"]           # preferred
    db = databroker.Broker.named("45id_xrf.yml")  # the old-style v0 API

# first use

If you did not use the `make_catalog.py` program to create the YAML file, you may need to 
install the _version sentinels_ in the MongoDB collection.  This is a *one-time setup* for 
an instance of a mongodb server and collection to fix this exception 
report: `RuntimeError: there is no version sentinel for the resource collection`

## Install Version Sentinels (if did not use `make_catalog.py`)

With a `db` instance (as shown above), install the version sentinels with these commands:

    from databroker.assets.utils import install_sentinels
    install_sentinels(db.v1._config["metadatastore"]["config"], version=1)

If already installed, a `RuntimeError` will be returned.
