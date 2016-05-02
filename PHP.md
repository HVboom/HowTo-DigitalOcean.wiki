## Description

> PHP, which stands for "PHP: Hypertext Preprocessor" is a widely-used Open
Source general-purpose scripting language that is especially suited for
Web development and can be embedded into HTML.  Its syntax draws upon C,
Java, and Perl, and is easy to learn.  The main goal of the language is to
allow web developers to write dynamically generated webpages quickly, but
you can do much more with PHP.

> :speech_balloon: _copied from package description_

* [PHP.net](http://www.php.net/)

## Setup PHP

* Follow the instruction to setup [PHP](https://www.digitalocean.com/community/tutorials/how-to-install-an-apache-mysql-and-php-famp-stack-on-freebsd-10-1):

    ```Bash
    sudo pkg install mod_php70 php70-mysqli
    sudo cp /usr/local/etc/php.ini-production /usr/local/etc/php.ini
    # ensure, that the _ini_ file is readable by the apache process
    sudo chmod o+r /usr/local/etc/php.ini
    ```

* Currently none of the available extension modules `pkg search php70` will be installed

* Activating [[Apache]] to serve PHP files, by creating a dedicated configuration file. (No direct manipulation of the Apache configuration)

* Test the installation by executing

    ```Bash
    # restart Apache
    sudo service apache24 restart
    # create the test file with content "<?php phpinfo(); ?>" & ensure it is readable
    sudo touch /usr/local/www/apache24/data/admin/info.php
    sudo bash -c 'echo "<?php phpinfo(); ?>" >> /usr/local/www/apache24/data/admin/info.php'
    sudo chmod o+r /usr/local/www/apache24/data/admin/info.php
    ```
