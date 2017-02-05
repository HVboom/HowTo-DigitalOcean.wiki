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