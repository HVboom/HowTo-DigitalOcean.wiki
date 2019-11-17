## Description

> MySQL is a very fast, multi-threaded, multi-user and robust SQL
(Structured Query Language) database server.

> :speech_balloon: _copied from package description_

* [MySQL.com](http://www.mysql.com/)

## Setup MySQL

* Follow the instruction to setup [MySQL](https://www.digitalocean.com/community/tutorials/how-to-install-an-apache-mysql-and-php-famp-stack-on-freebsd-10-1):

    ```Bash
    sudo pkg install mysql57-server
    sudo sysrc mysql_enable=yes
    sudo service mysql-server start
    ```

* Secure MySQL by running: `sudo mysql_secure_installation`

* Test the installation by executing: `mysqladmin --user root --password version status proc`
  * Troubleshooting:
    ```Bash
    mysqladmin: connect to server at 'localhost' failed
    error: 'Your password has expired. To log in you must change it using a client that supports expired passwords.'
    ```

    Login with `mysql --user root --password` and execute `ALTER USER USER() IDENTIFIED BY '<new_password>';`

* Setup [[phpMyAdmin]] to maintain your data bases


## Backup all databases

* Create a backup script `/usr/local/share/bin/mysql_backup`

  ```Bash
  #!/usr/local/bin/bash

  TODAY=$(date '+%Y%m%d_%H%M%S')
  BACKUPDIR=$HOME/mysql_backup/$TODAY

  # Options for InnoDB
  OPTIONS="--single-transaction --set-gtid-purged=OFF --add-drop-database --triggers --routines --events"

  echo "Save MySQL backups into $BACKUPDIR"
  mkdir -p $BACKUPDIR
  cd $BACKUPDIR

  DATABASES=`mysql --login-path=local -Bse 'show databases'`
  for DATABASE in $DATABASES; do
    if [ "$DATABASE" != "information_schema" ]; then
      echo "  Backup $DATABASE..."
      mysqldump --login-path=local $DATABASE $OPTIONS > ${DATABASE}.sql
    fi
  done
  ```

* Store an encrypted version of the _root_ user password 
  * you will be prompted to enter the password
  * the command will create the file `$HOME/.mylogin.cnf`

  ```Bash
  mysql_config_editor set --login-path=local --host=localhost --user=root --password
  ```

* Run the backup script at any time: `mysql_backup`


## Upgrade to new version

* Create a backup of your databases: `mysql_backup`
* Follow the instructions to check [prerequisites](https://dev.mysql.com/doc/refman/8.0/en/upgrade-prerequisites.html)
* Shutdown MySQL: `sudo service mysql-server stop` or `mysqladmin --login-path=local shutdown`
* Upgrade to newest version: `sudo pkg install mysql80-server`
* Start the MySQL daemon again, which will automatically run necessary upgrades: `sudo service mysql-server start` 
