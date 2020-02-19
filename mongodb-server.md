# first use

This is a one-time setup for an instance of a mongodb server and collection to fix this exception report: `RuntimeError: there is no version sentinel for the resource collection`

Run this command **after** `db = databroker.Broker.named(the_yaml_file)`:

```
from databroker.assets.utils import install_sentinels
install_sentinels(db.reg.config, version=1)
```

# mongodb installation (Ubuntu)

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