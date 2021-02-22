# MongoDB installation

## APS (RedHat)

For the MongoDB server at APS beam lines, use `s100apps.xray.aps.anl.gov`.  

Soon to be replaced by `dbbluesky1`, `dbbluesky2`, ...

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

# Databroker

Next, proceed with installation of a YAML configuration file that describes 
how Bluesky's databroker will connect with the MongoDB server.  Read 
more: https://github.com/BCDA-APS/use_bluesky/blob/main/install/README.md#install-databroker-configuration-file