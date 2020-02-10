## Description

> The Apache HTTP Server Project is an effort to develop and maintain an
open-source HTTP server for various modern desktop and server operating
systems, such as UNIX and Windows NT. The goal of this project is to
provide a secure, efficient and extensible server which provides HTTP
services in sync with the current HTTP standards.
The 2.x branch of Apache Web Server includes several improvements like
threading, use of APR, native IPv6 and SSL support, and many more.

> :speech_balloon: _copied from package description_

* [Apache.org](http://httpd.apache.org/)

## Setup Apache

* Follow the instruction to setup [Apache](https://www.digitalocean.com/community/tutorials/how-to-install-an-apache-mysql-and-php-famp-stack-on-freebsd-10-1):

    ```Bash
    sudo pkg install apache24
    sudo sysrc apache24_enable=yes
    sudo service apache24 start
    ```
* All configuration files can be found in GitLab repository [ApacheConfiguration](https://gitlab.hvboom.org/HVboom/ApacheConfiguration)

### Enable virtual hosts

> Remark: All files in the _/usr/local/etc/apache24/Includes_ directory are automatically sourced into the configuration (see end of file _/usr/local/etc/apache24/httpd.conf_)

* Defining a default configuration _/usr/local/etc/apache24/Includes/000_vhost_080_default.conf_ as a fallback

    ```ApacheConf
    <VirtualHost *:80>
      ServerName hvboom.org
      ServerAlias www.hvboom.org dev.hvboom.org
      DocumentRoot "/usr/local/www/apache24/data"
    </VirtualHost>
    ```

    * ensure, that the _configuration_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/000_vhost_080_default.conf
        ```

* Restart Apache to use the new configuration files `sudo service apache24 restart`


### Activate PHP

* [[PHP]] installation instructions

* Create a new configuration file _/usr/local/etc/apache24/Includes/php.conf_

    ```ApacheConf
    <IfModule php7_module>
      #
      # DirectoryIndex: sets the file that Apache will serve if a directory
      # is requested.
      #
      # Override the default behaviour
      #
      <IfModule dir_module>
        DirectoryIndex index.php index.html
      </IfModule>

      #
      # Special treatment of PHP files
      #
      <FilesMatch "\.php$">
        SetHandler application/x-httpd-php
      </FilesMatch>
      <FilesMatch "\.phps$">
        SetHandler application/x-httpd-php-source
      </FilesMatch>
    </IfModule>
    ```

    * ensure, that the _ini_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/php.conf
        ```

  
### Activate Phusion Passenger

* [[Phusion Passenger]] installation instructions

* Create an Apache configuration file _/usr/local/etc/apache24/modules.d/080_mod_passenger.conf_:

    ```ApacheConf
    LoadModule passenger_module /home/passenger/.rvm/gems/ruby-2.4.0@PhusionPassenger/gems/passenger-5.1.2/buildout/apache2/mod_passenger.so
    <IfModule mod_passenger.c>
      # Write a debug file with warnings
      # https://www.phusionpassenger.com/library/config/apache/reference/#logging-and-debugging-options
      PassengerLogLevel 2
      PassengerLogFile /var/log/passenger_debug.log

      # Turn on extended error pages
      # https://www.phusionpassenger.com/library/config/apache/reference/#passengerfriendlyerrorpages
      PassengerFriendlyErrorPages on

      PassengerRoot /home/passenger/.rvm/gems/ruby-2.4.0@PhusionPassenger/gems/passenger-5.1.2
      # Do not set the default ruby, because otherwise you have to set the ruby version in the vhost too
      # PassengerDefaultRuby /home/passenger/.rvm/gems/ruby-2.4.0@PhusionPassenger/wrappers/ruby
    </IfModule>
    ```

    * ensure, that the _module configuration_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/modules.d/080_mod_passenger.conf
        ```

* Restart Apache to use the new configuration files `sudo service apache24 restart`


### Activate GitLab

* [[GitLab]] installation instructions

* Create an Apache configuration file _/usr/local/etc/apache24/Includes/020_vhost_080_gitlab.conf_:

    ```ApacheConf
    <VirtualHost *:80>
      ServerName GitLab.HVboom.org
      DocumentRoot "/home/git/gitlab/public"
      # Necessary to find used scripts like the "bash" shell
      PassengerLoadShellEnvvars on

      # Do not use the default ruby
      # PassengerRuby /home/git/.rvm/wrappers/ruby-2.3.3/ruby

      RailsBaseURI "/"
      <Directory "/home/git/gitlab/public">
        Require all granted
        Options -MultiViews 
      </Directory>
    </VirtualHost>
    ```

    * ensure, that the _include_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/020_vhost_080_gitlab.conf
        ```

* Restart Apache to use the new configuration files `sudo service apache24 restart`


### Setup virtual host for phpMyAdmin

* [[phpMyAdmin]] installation instructions

* Create an Apache configuration file _/usr/local/etc/apache24/Includes/030_vhost_080_phpmyadmin.conf_:

    ```ApacheConf
    <VirtualHost *:80>
      ServerName phpMyAdmin.HVboom.org
      DocumentRoot "/usr/local/www/apache24/data/admin/phpMyAdmin"

      <Directory "/usr/local/www/apache24/data/admin/phpMyAdmin">
        Require all granted
        Options -MultiViews 
      </Directory>
    </VirtualHost>
    ```

    * ensure, that the _include_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/030_vhost_080_phpmyadmin.conf
        ```

* Restart Apache to use the new configuration files `sudo service apache24 restart`


### Setup virtual host for user specific [[Ruby On Rails]] applications

* Create an Apache configuration file _/usr/local/etc/apache24/Includes/040_vhost_080_rails_development.conf_:

    > Remark: [Rails](Ruby On Rails) application served through [[Phusion Passenger]]

    * The application has to be located in /home/*user*/RubyOnRails/*application*
    * The URL to serve the application will be *user*.*application*.ror.HVboom.org

    ```ApacheConf
    LoadModule vhost_alias_module libexec/apache24/mod_vhost_alias.so

    <VirtualHost *:80>
      # Serve user specific rails applications in development mode
      #
      # The application has to be located in /home/<user>/RubyOnRails/<application>
      # The URL to serve the application will be <user>.<application>.ror.HVboom.org
      #
      # ATTENTION: <user> and <application> have to be all lowercase

      UseCanonicalName Off

      ServerAlias *.ror.HVboom.org
      VirtualDocumentRoot "/home/%1/RubyOnRails/%2/public"

      PassengerAppEnv "development"
      RailsBaseURI "/"
      <Directory "/home/*/RubyOnRails/*/public">
        Require all granted
        Options -MultiViews 
      </Directory>
    </VirtualHost>
    ```

    * ensure, that the _include_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/040_vhost_080_rails_development.conf
        ```

    * Restart Apache to use the new configuration files `sudo service apache24 restart`


### Setup virtual host for productive [[Ruby On Rails]] applications

* Create an Apache configuration file _/usr/local/etc/apache24/Includes/050_vhost_080_rails_production.conf_:

    > Remark: [Rails](Ruby On Rails) application served through [[Phusion Passenger]]

    * The application has to be located in /home/*application*/RubyOnRails/*application*
    * The URL to serve the application will be *application*.HVboom.org

    ```ApacheConf
    LoadModule vhost_alias_module libexec/apache24/mod_vhost_alias.so

    <VirtualHost *:80>
      # Serve user specific rails applications in development mode
      #
      # The application has to be located in /home/<application>/RubyOnRails/<application>
      # The URL to serve the application will be <application>.HVboom.org
      #
      # ATTENTION: <application> has to be all lowercase

      UseCanonicalName Off

      ServerAlias *.HVboom.org
      VirtualDocumentRoot "/home/%1/RubyOnRails/%1/public"

      PassengerAppEnv "production"
      RailsBaseURI "/"
      <Directory "/home/*/RubyOnRails/*/public">
        Require all granted
        Options -MultiViews 
      </Directory>
    </VirtualHost>
    ```

    * ensure, that the _include_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/050_vhost_080_rails_production.conf
        ```

    * Restart Apache to use the new configuration files `sudo service apache24 restart`


### Setup basic authentication for restricted areas

* Create a _.htaccess_ file in the directory you want to secure, e.g. _/usr/local/www/apache24/data/admin_:

    ```Apacheconf
    AuthType Basic
    AuthName "Restricted Files"
    AuthUserFile /usr/local/etc/apache24/.admin.htpasswd
    Require valid-user
    ```

   * Tip: use different password files to be even more secure

* Create the password file _/usr/local/etc/apache24/.admin.htpasswd_:

    ```Bash
    sudo touch /usr/local/etc/apache24/.admin.htpasswd
    sudo chmod o+r /usr/local/etc/apache24/.admin.htpasswd
    ```

* Create the credentials: `sudo htpasswd /usr/local/etc/apache24/.admin.htpasswd <username>`

* Enable the _.htaccess_ feature for the directory you want to secure _/usr/local/etc/apache24/Includes/admin.conf_:

    ```Apacheconf
    <Directory "/usr/local/www/apache24/data/admin">
      # AllowOverride controls what directives may be placed in .htaccess files.
      # It can be "All", "None", or any combination of the keywords:
      #   AllowOverride FileInfo AuthConfig Limit
      #
      AllowOverride AuthConfig
    </Directory>
    ```

    * ensure, that the _include_ file is readable by the apache process

        ```Bash
        sudo chmod o+r /usr/local/etc/apache24/Includes/admin.conf
        ```

    * Restart Apache to use the new configuration files `sudo service apache24 restart`