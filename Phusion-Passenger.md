## Description

> Easy, Scalable & Reliable
Web App Deployment
for Ruby, Python, Node.js, Meteor

> :speech_balloon: _copied from the home page_

* [PhusionPassenger.com](https://www.phusionpassenger.com)


## Setup Phusion Passenger

* As a precondition you need an up-to-date [[Ruby]] and [[Node.js]] installation to serve [[Rails]] applications.

* Install the _passenger_ gem by creating a specific _$HOME/PhusionPassenger/Gemfile_

    ```Ruby
    #ruby=ruby-2.2.1
    #ruby-gemset=PhusionPassenger
    #
    source 'https://rubygems.org'
    
    # Run Rails applications in an Apache web server (see Phusion Passenger homepage https://www.phusionpassenger.com)
    gem 'passenger', '~>5.0'
    ```

    * The way [[RVM]] is installed ensures, that the gem is automatically installed, if you go into the directory with `cd $HOME/PhusionPassenger`:

        ```Bash
        > ruby-2.2.1 - #gemset created /home/freebsd/.rvm/gems/ruby-2.2.1@PhusionPassenger
        > ruby-2.2.1 - #generating PhusionPassenger wrappers..........
        > installing gem bundler --no-ri --no-rdoc.
        > Fetching gem metadata from https://rubygems.org/..........
        > Fetching version metadata from https://rubygems.org/..
        > Resolving dependencies...
        > Installing rack 1.6.4
        > Installing passenger 5.0.21 with native extensions
        > Bundle complete! 1 Gemfile dependency, 4 gems now installed.
        > Use `bundle show [gemname]` to see where a bundled gem is installed.
        ```

* Create the Apache module (see [Phusion Passenger instruction](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/digital_ocean/apache/oss/rubygems_rvm/install_passenger.html))

    > Enhancement: probably it would be better to have a dedicated user for this belonging to the _www_ group

    ```Bash
    # enable the user running the Apache service to access the Passenger files
    chmod -R o+X "$HOME/.rvm/gems/ruby-2.2.1@PhusionPassenger/gems/passenger-5.0.21"
    chmod o+x "$HOME/.rvm/gems/ruby-2.2.1@PhusionPassenger/gems"
    chmod o+x "$HOME/.rvm/gems/ruby-2.2.1@PhusionPassenger"
    chmod o+x "$HOME/.rvm/gems"
    chmod o+x "$HOME/.rvm"
    chmod o+x "$HOME/"

    # compile Apache module
    passenger-install-apache2-module  --languages ruby,nodejs

    > ...
    
    > --------------------------------------------
    > 
    > Validating installation...
    > 
    >  * Checking whether this Passenger install is in PATH... ✓
    >  * Checking whether there are no other Passenger installations... ✓
    >  * Checking whether Apache is installed... ✓
    >  * Checking whether the Passenger module is correctly configured in Apache... ✓
    > 
    > Everything looks good. :-)

    # because user _www_ and _git_ uses executables and files the permission need to be not so strict.
    sudo chmod -R o+X "$HOME/.rvm/gems/ruby-2.2.1@PhusionPassenger"
    ```

* Create an Apache configuration file _/usr/local/etc/apache24/modules.d/080_mod_passenger.conf_:

    ```Apacheconf
    LoadModule passenger_module /home/freebsd/.rvm/gems/ruby-2.2.1@PhusionPassenger/gems/passenger-5.0.21/buildout/apache2/mod_passenger.so
    <IfModule mod_passenger.c>
      # Write a debug file with warnings
      # https://www.phusionpassenger.com/library/config/apache/reference/#logging-and-debugging-options
      # Log level from 0 (crit) - 7 (debug 3)
      # PassengerLogLevel 2
      # PassengerLogFile /var/log/passenger_debug.log

      # Turn on extended error pages
      # https://www.phusionpassenger.com/library/config/apache/reference/#passengerfriendlyerrorpages
      # PassengerFriendlyErrorPages on

      PassengerRoot /home/freebsd/.rvm/gems/ruby-2.2.1@PhusionPassenger/gems/passenger-5.0.21
    </IfModule>
    ```

* Test the installation

    ```Bash
    passenger-config validate-install

    > -------------------------------------------------------------------------

    > Checking whether there are multiple Apache installations...
    > Only a single installation detected. This is good.

    > -------------------------------------------------------------------------

    >  * Checking whether this Passenger install is in PATH... ✓
    >  * Checking whether there are no other Passenger installations... ✓
    >  * Checking whether Apache is installed... ✓
    >  * Checking whether the Passenger module is correctly configured in Apache... ✓

    > Everything looks good. :-)
    ```

    ```Bash
    passenger-memory-stats

    > Version: 5.0.15
    > Date   : 2015-08-23 19:11:59 +0200

    > ---------- Apache processes -----------
    > PID    PPID   VMSize    Resident  Name
    > ---------------------------------------
    > 69015  1      111.0 MB  0.4 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT
    > 69026  69015  111.0 MB  0.0 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT
    > 69027  69015  111.0 MB  0.1 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT
    > 69028  69015  111.0 MB  0.0 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT
    > 69029  69015  111.0 MB  0.0 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT
    > 69030  69015  111.0 MB  0.0 MB    /usr/local/sbin/httpd -DNOHTTPACCEPT


    > -------- Nginx processes ---------



    > ----- Passenger processes -----
    > PID    VMSize   Resident  Name
    > -------------------------------
    > 69020  70.2 MB  0.7 MB    PassengerAgent watchdog
    > 69022  70.4 MB  1.6 MB    PassengerAgent core
    > 69024  69.9 MB  0.6 MB    PassengerAgent ust-router
    ```


## Troubleshooting

### Passenger does not serve [[Rails]] applications anymore

  > Forbidden

  > You don't have permission to access / on this server.

**Cause**: Apache 2.4.17 mod_autoindex incompatibility (see phusion/passenger#1642)

**Solution**:

1. Edit file _/home/freebsd/.rvm/gems/ruby-2.2.1@PhusionPassenger/gems/passenger-5.0.21/src/apache2_module/Hooks.cpp_ 

    ```C++
    1516       // fix for isse #1642 - see https://github.com/phusion/passenger/pull/1642
    1517       // r->handler = "";
    1518       r->handler = "passenger-skip-autoindex";
    ```

2. Recompile `passenger-install-apache2-module  --languages ruby,nodejs`

3. Adjust file permissions: `sudo chmod -R o+X "$HOME/.rvm/gems/ruby-2.2.1@PhusionPassenger"`