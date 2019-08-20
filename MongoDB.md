### What is MongoDB?

MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need

***


### MongoDB Version
This tutorial installs MongoDB 4.2 Community Edition . For other versions of MongoDB, refer to the corresponding version of the manual.

***


### Platform Support

MongoDB only provides packages for the following 64-bit LTS (long-term support) Ubuntu releases:

* 16.04 LTS (xenial)
* 18.04 LTS (bionic)

***


### Installation Guide

**1. Import the public key used by the package management system.**

From a terminal, issue the following command to import the MongoDB public GPG Key from https://www.mongodb.org/static/pgp/server-4.2.asc:

```
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```
The operation should respond with an OK.

**2. Create a list file for MongoDB.**


Create a list file for MongoDB.

Create the list file /etc/apt/sources.list.d/mongodb-org-4.2.list for your version of Ubuntu.

Click on the appropriate tab for your version of Ubuntu. If you are unsure of what Ubuntu version the host is running, open a terminal or shell on the host and execute lsb_release -dc.

The following instruction is for Ubuntu 16.04 (Xenial).

Create the /etc/apt/sources.list.d/mongodb-org-4.2.list file for Ubuntu 16.04 (Xenial):

```
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```

**3. Reload local package database.**

Issue the following command to reload the local package database:

```
sudo apt-get update
```
**4. Install the MongoDB packages.**

Install either the latest stable version of MongoDB.

```
sudo apt-get install -y mongodb-org
```

***


### Run MongoDB Community Edition


1. **Start MongoDB.**

Issue the following command to start mongod:

```
sudo service mongod start

```

2. **Verify that MongoDB has started successfully.**

Verify that the mongod process has started successfully by checking the contents of the log file at /var/log/mongodb/mongod.log for a line reading

```
[initandlisten] waiting for connections on port 27017

```

27017 is the default port the standalone mongod listens on

3. **Stop MongoDB.**

```
sudo service mongod stop

```

4. **Restart MongoDB.**

```
sudo service mongod restart
```










