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

1. `mkdir ~/.local/share/intake`
1. `make_catalog.py MongoDb_hostname catalog_name -o ~/.local/share/intake`

The `make_catalog.py`, from this repository, will create the YAML configuration used
by databroker and MongoDB to store data for Bluesky.  If using the legacy _Broker_ 
style, it will also try the one-time setup (see below) to install version sentinels
for databroker in the pertinent MongoDB databases.

EXAMPLE

Note: Here we create a catalog named `quokka_intake`.  *There is no established convention.*
To consider enabling the goal of _easily discoverable data repositories_, consider
a consistent pattern such as the beam line and station: 45-ID-B might use a catalog
named `45idb` or some pattern including that (perhaps `45idb_2021` for all data collected
in the year 2021).

```sh
bash ~ $ make_catalog.py poof quokka_intake -o ~/.local/share/intake
wrote: /home/prjemian/.local/share/intake/quokka_intake.yml
runs in the 'quokka_intake' catalog: 0
bash ~ $ more ~/.local/share/intake/quokka_intake.yml
sources:
  quokka_intake:
    args:
      asset_registry_db: mongodb://poof:27017/quokka_intake-file_refs
      metadatastore_db: mongodb://poof:27017/quokka_intake-run_data
    driver: bluesky-mongo-normalized-catalog
```

# Define a databroker instance

Consider the YAML file `~/.local/share/intake/quokka_intake.yml`, create a `db` instance:

    db = databroker.catalog["quokka_intake"]

# (legacy) first use when using `Broker`-style catalogs

If you did not use the `make_catalog.py` program to create the YAML file, you may need to 
install the _version sentinels_ in the MongoDB collection.  This is a *one-time setup* for 
an instance of a mongodb server and collection to fix this exception 
report: `RuntimeError: there is no version sentinel for the resource collection`

## Install Version Sentinels (if did not use `make_catalog.py`)

With a `db` instance (as shown above), install the version sentinels with these commands:

    from databroker.assets.utils import install_sentinels
    install_sentinels(db.v1._config["metadatastore"]["config"], version=1)

If already installed, a `RuntimeError` will be returned.
