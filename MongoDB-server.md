# MongoDB installation

## APS (RedHat)

For the MongoDB server at APS beam lines, use `s100apps.xray.aps.anl.gov`.  

## (Ubuntu)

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
bash ~/.config/databroker $ ~/Documents/projects/use_bluesky/admin/make_catalog.yml wow test_4
wrote: test_4.yml
test_4: installing version sentinels
runs in the catalog: 0
bash ~/.config/databroker $ ~/Documents/projects/use_bluesky/admin/make_catalog.yml wow test_4
wrote: test_4.yml
test_4: version sentinels already installed
runs in the catalog: 0
bash ~/.config/databroker $ more test_4.yml
assets:
  class: Registry
  config:
    database: test_4-resources
    host: wow
    port: 27017
  module: databroker.assets.mongo
description: heavyweight shared database
metadatastore:
  class: MDS
  config:
    database: test_4-runs
    host: wow
    port: 27017
    timezone: US/Central
  module: databroker.headersource.mongo
```

# first use

If you did not use the `make_catalog.py` program to create the YAML file, you may need to 
install the _version sentinels_ in the MongoDB collection.  This is a one-time setup for 
an instance of a mongodb server and collection to fix this exception 
report: `RuntimeError: there is no version sentinel for the resource collection`

EXAMPLE

Consider a YAML file named `cat_name.yml`.  Access the catalog with either of these constructors:

    db = databroker.Broker.named("cat_name.yml")  # the old-style v0 API
    db = databroker.catalog["cat_name"]           # preferred

## Install Version Sentinels

Then install the version sentinels with these commands:

    from databroker.assets.utils import install_sentinels
    install_sentinels(db.v1._config["metadatastore"]["config"], version=1)

If already installed, a `RuntimeError` will be returned.
