## Description

> Mongo (from "humongous") is a high-performance, open source, schema-free, document-oriented database. A common name in the "NOSQL" community.

> :speech_balloon: _copied from package description_

* [MongoDB.com](https://www.mongodb.com/)

## Setup MongoDB

* Follow the instruction to setup [MongoDB](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-freebsd-10-1):

    ```Bash
    sudo pkg install mongodb36
    sudo sysrc mongod_enable =yes
    sudo service mongod start
    ```

* Adjust the configuration in `/usr/local/etc/mongodb.conf` to setup dedicated directories and another port (optional step)

    ```Yaml
    ...
    # Where and how to store data.
    storage:
      dbPath: /var/db/mongodb
      directoryPerDB: true
      journal:
        enabled: true
    #  engine:
    #  mmapv1:
      wiredTiger:
        engineConfig:
          directoryForIndexes: true
    ...
    # network interfaces
    net:
      port: 9000
    ...
    ```

* Test the installation by executing `sudo mongo` or `sudo mongo --port 9000`, if you have adjusted the port