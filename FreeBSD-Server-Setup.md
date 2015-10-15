## Get an account on [Digital Ocean](https://digitalocean.com) to setup a new droplet.

I choose:

* Minimal pricing plan for 5$ a month
* FreeBSD 10.1
* FQDN: Dev.HVboom.net (living on 46.101.219.241 - IPV6: 2a03:b0c0:3:d0::4b:3001)
* Create the necessary SSH keys for the default user _freebsd_ and paste the public key to DigitalOcean

  ```bash
  key-gen -t rsa -C Dev.HVboom.net
  ...
  cat $HOME/.ssh/id_rsa.pub
  ```

## Doing the basic setup to secure the VPS and install the basics:

### Setup DNS

* Setup DNS to reach the droplet by name see [DNS Setup](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean)

    | Record type | Name | IP address              | Comment                |
    |:-----------:|:----:|:------------------------|:-----------------------|
    | A           | @    | 46.101.219.241          |                        |
    | AAAA        | @    | 2a03:b0c0:3:d0::4b:3001 |                        |
    | CNAME       | *    | hvboom.net.             | enable virtual hosts   |
    | TXT         | @    | v=spf1 a -all           | legitimate mail server |


### Basic setup

* Follow the instructions for the [Initial Server Setup](https://www.digitalocean.com/community/tutorials/how-to-get-started-with-freebsd-10-1)
    * Login `ssh freebsd@HVboom.net`
    * Follow the instruction to change the default shell to _Bash_

* Update everything to the latest versions: 

    * Do not install source code (_/usr/src/_) for core system, because I do no plan to compile it on my own.
      Change the configuration file _/etc/freebsd-update.conf_:

        ```Bash
        ...
        # Components of the base system which should be kept updated.
        # Components src world kernel
        Components world kernel
        ...
        ```

    * Update core system

        ```Bash
        sudo freebsd-update fetch install
        # Restart server after upgrading core system (not really necessary - its just a matter of safety)
        sudo shutdown -r now
        ```

    * Upgrade installed packages

        ```Bash
        sudo pkg upgrade
        ```
    
    * Upgrade installed ports
    
        1. First time to upgrade installed ports

            ```Bash
            sudo portsnap fetch update
            # Install portupgrade & use it
            cd /usr/ports/ports-mgmt/portupgrade/
            sudo make install clean
            sudo portupgrade -a
            ```

    
        2. All other times
            ```Bash
            sudo bash -c 'portsnap fetch update && portupgrade -a'
            ```

* Automatically check for new system patches

    * Adding following line to _/etc/crontab_:

        ```Bash
        ...
        # Check for core system patches 
        @daily                                  root    freebsd-update -t freebsd cron
        ```
        
    * Adding following line to _/home/freebsd/.profile_, because this user is informed about core system updates by mail:

        ```Bash
        # Check for mail - like core system update messages
        mail
        ```

#### Setup _Bash_ profile for all users

* Add following lines to the end of _/etc/profile_:

    ```Bash
    # Source global definitions
    globalSettings="/usr/local/share/bash"
    if [ -e "$globalSettings/profile" ]
    then
      . "$globalSettings/profile"
    fi
    ```

* Create a global profile file _/usr/local/share/bash/profile_:

    ```Bash
   # setup directories
    globalSettings="/usr/local/share/bash"
    userSettings="$HOME"
 
    # no access for others :-)
    umask 007
 
    # start SSH agent to simplify the passphrase usage
    if [ -r "$globalSettings/.ssh_agent" ]
    then
      . "$globalSettings/.ssh_agent"
    fi
 
    # create user specific directories: bin and tmp
    if [ -z $FIRST_RUN ]
    then
      mkdir -p "$HOME/bin"
      mkdir -p "$HOME/tmp"
    fi
 
    set -o vi
    set editor=vi
    set pager=less
    # set term=rxvt
    [ -z "$SSH_CLIENT" ] && stty istrip
 
    # define prompt
    export PS1=`whoami`'@'`hostname`':${PWD##$HOME}> '

    # copy default .profile
    if [ ! -r "$HOME/.profile" ]
    then
      cp "$globalSettings/.profile" "$HOME"
    fi

    # copy default RVM options
    if [ ! -r "$HOME/.rvmrc" ]
    then
      cp "$globalSettings/.rvmrc" "$HOME"
    fi
 
    # copy default VIM options
    if [ ! -r "$HOME/.vimrc" ]
    then
      cp "$globalSettings/.vimrc" "$HOME"
    fi
 
    # set user scripts as first choice
    if [ -d "$HOME/bin" ] && [ -z $FIRST_RUN ]
    then
      export PATH="$HOME/bin:$PATH"
    fi
    
    # global settings first
    if [ -r "$globalSettings/.alias" ]
    then
      . "$globalSettings/.alias"
    fi
    # user settings
    if [ -r "$userSettings/.alias" ]
    then
      . "$userSettings/.alias"
    fi
    
    # user settings
    if [ -r "$userSettings/.profile" ]
    then
      . "$userSettings/.profile"
    fi
    if [ -r "$userSettings/.bashrc" ]
    then
      . "$userSettings/.bashrc"
    fi
    
    # some parts are to be executed only ones
    export FIRST_RUN="FALSE"
    ```   

* Create a global alias file _/usr/local/share/bash/.alias_:

    ```Bash
    alias ls='ls -AF'
    alias ll='ls -la'
    alias lll='ll | more'
    alias ltr='ll -tr'

    alias more='less'
    alias cls='clear'
    alias mkdir='mkdir -p'
    alias myps='ps -Ax | grep `whoami` | sort -b -k 6,6'
    alias count='ls -1 | wc -l'

    # use VIM, if installed
    if [ -x `which vim` ]
    then
      alias vi='vim'
      alias view='vim -R'
    fi

    # find shortcuts
    alias fn='find . -name '
    alias fh='find . -name "*.h*" 2>/dev/null | xargs grep '
    alias fcpp='find . -name "*.cpp" 2>/dev/null | xargs grep '
    alias fm='find . -name "[mM]akefile*" 2>/dev/null | xargs grep '
    alias fpy='find . -name "*.py" 2>/dev/null | xargs grep '
    alias fru='find . -name "*.ru" 2>/dev/null | xargs grep '
    alias gf='find . -type f 2>/dev/null | xargs grep '
    ```


#### Setup SSH agent

* Running the SSH agent automatically by creating _/usr/local/share/bash/.ssh_agent_:

    ```Bash
    SSH_DIR="$HOME/.ssh"
    SSH_ENV="$SSH_DIR/environment"
    
    function start_agent {
      echo "Initialising new SSH agent..."
      /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
      chmod 600 "${SSH_ENV}"
      source "${SSH_ENV}" > /dev/null
      /usr/bin/ssh-add;
      ps -efp ${SSH_AGENT_PID} > /dev/null && echo succeeded
    }
    
    # Source SSH settings, if applicable
    if [ -f "${SSH_ENV}" ]; then
      source "${SSH_ENV}" > /dev/null
      ps -efp ${SSH_AGENT_PID} > /dev/null || {
        start_agent;
      }
    else
      if [ -d "${SSH_DIR}" ]
      then
        start_agent;
      fi
    fi
    ```

* run that file automatically on login by adding following code to the global _/usr/local/share/bash/profile_:

    ```Bash
    # Start the SSH agent for GitHub
    if [ -r "$globalSettings/.ssh_agent" ]; then
      . "$globalSettings/.ssh_agent"
    fi
    ```

### Setup [Firewall](https://www.digitalocean.com/community/tutorials/recommended-steps-for-new-freebsd-10-1-servers) (only the TCP part)

* Define firewall rules by editing _/etc/rc.conf_:

    ```Bash
    # Allow SSH connections
    sshd_enable="YES"
    
    # Firewall settings
    firewall_enable="YES"
    firewall_quiet="YES"
    firewall_type="workstation"
    firewall_myservices="ssh http https sftp smtp"
    firewall_allowservices="any"
    firewall_logdeny="YES"  
    ```

* Limit login attempts by editing _/etc/sysctl.conf_:

    ```Bash
    ...
    # Firewall restrictions
    net.inet.ip.fw.verbose_limit=5 
    ```

* Restart service: `sudo service ipfw restart`

### Setup [Timezone](https://www.digitalocean.com/community/tutorials/recommended-steps-for-new-freebsd-10-1-servers)

* Select appropriate timezone for the server located in _Frankfurt_:
    * `sudo tzsetup`
    * _No_ to the UTC question
    * _8 Europe_
    * _15 Germany_
    * _1 most locations_
    * confirm _CEST_

* Define timezone synchronisation rules by editing _/etc/rc.conf_:

    ```Bash
    ...
    # Timezone synchronisation
    ntpd_enable="YES"
    ntpd_sync_on_start="YES"
    ```

### Extra swap space

* Follow the instruction for the configuration of [extra swap space](https://www.digitalocean.com/community/tutorials/recommended-steps-for-new-freebsd-10-1-servers)


# TODO

below is all *old* stuff - needs to be updated to FreeBSD :-)

* Add support for [Git](https://github.com/git/git) (see [Install Git](https://digitalocean.com/community/articles/how-to-install-git-on-a-centos-6-4-vps)) `sudo yum install git`
    * Setup your Git name and email
```Bash
git config --global user.name "HVboom"
git config --global user.email "GitHub@HVboom.ch"
```
* Setup [SSH keys](https://help.github.com/articles/generating-ssh-keys) with a passphrase to access your [GitHub](https://github.com) account
```Bash
ssh-keygen -t rsa -C "GitHub@HVboom.ch"
# Test connection after copying the contents of the file $HOME/.ssh/id_rsa.pub to your GitHub account
ssh -T git@github.com
```
* Add the development tools 
```Bash
sudo yum groupinstall 'Development Tools'
sudo yum curl-devel httpd-devel wget
```
* Now we can compile [Node.js](http://lexsheehan.blogspot.ch/2013/03/how-to-install-nodejs-on-centos.html) necessary to use the rails asset pipeline
    * The latest version is [node-v0.10.26.tar.gz](http://nodejs.org/download/)
```Bash
cd /usr/src
sudo wget http://nodejs.org/dist/node-latest.tar.gz
sudo tar zxvf node-latest.tar.gz
cd node-v0.10.26  # change to whatever is the latest version
sudo ./configure
sudo make
sudo make install
node --version

# because the PATH variable used when starting the Apache server does not contain /usr/local/bin do a symlink into /usr/bin
cd /usr/bin
sudo ln -s /usr/local/bin/node .
```
* Install developer package of [SQLite](http://www.sqlite.org) `sudo yum install sqlite-devel`
* Setup [Apache](https://www.digitalocean.com/community/articles/how-to-setup-a-rails-4-app-with-apache-and-passenger-on-centos-6)
```Bash
# install Apache package
sudo yum install httpd
# start Apache on every reboot of your droplet
sudo chkconfig httpd on
# enable virtual hosts by un-commenting "NameVirtualHost *:80" near the bottom 
sudo vi /etc/httpd/conf/httpd.conf
# launch Apache
sudo service https start

# install Passenger
gem install passenger

```

## Setup Ruby-On-Rails
* Install [RVM](https://rvm.io) `\curl -L https://get.rvm.io | bash -s stable --autolibs=enabled`
* Install latest [Ruby](https://www.ruby-lang.org/de/) version `rvm install ruby` and set it as default `rvm --default use ruby-2.1.1`

## Setup a new application using the [Rails App Composer](https://github.com/RailsApps/rails_apps_composer)
```Bash
mkdir LVZ-App
cd LVZ-App
rvm use ruby-2.1.1@LVZ-App --ruby-version --create
gem install rails --pre # get 4.1rc
gem install rails_apps_composer
gem install rvm # (only needed if creating a project-specific rvm gemset)
rails_apps_composer new .
```

### Used recipes and preferences to install the app:
```
Lvz App
========================

This application was generated with the rails_apps_composer gem:
https://github.com/RailsApps/rails_apps_composer
provided by the RailsApps Project:
http://railsapps.github.io/

________________________

Recipes:

* admin
* controllers
* email
* email_dev
* extras
* frontend
* gems
* git
* init
* models
* readme
* routes
* setup
* testing
* views

Preferences:

* git: true
* dev_webserver: passenger
* prod_webserver: passenger
* database: sqlite
* templates: haml
* unit_test: rspec
* integration: cucumber
* continuous_testing: guard
* fixtures: factory_girl
* frontend: bootstrap3
* email: smtp
* authentication: devise
* devise_modules: invitable
* authorization: pundit
* form_builder: none
* starter_app: none
* admin: rails_admin
* quiet_assets: true
* local_env_file: figaro
* better_errors: true
* ban_spiders: true
* jsruntime: false
* github: true
* mailcatcher: true
* mail_view: true

________________________

License
```

### Errors during the installation
Following has to be fixed afterwards, because the recipe für the _Devise Confirmable_ option does not work correctly:

File **app/services/create_admin_service.rb**
* Add `user.confirm!` right after `user.admin!`

File **db/seed.rb**
* Remove the line `user.confirm!`

Run `bundle exec rake db:seed` to add the missing first admin user

### Advantage of gem Hub
* Take full advantage of gem Hub by sourcing `source $HOME/.alias_hub`, when entering your application directory
```Bash
# file $HOME/.alias_hub
echo "alias hub as git - use the best of both"
eval "$(hub alias -s)"
```