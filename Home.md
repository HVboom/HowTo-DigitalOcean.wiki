Welcome to the HowTo-DigitalOcean wiki!

## Get an account on [Digital Ocean](https://digitalocean.com) to setup a new droplet.

I choose:
* Minimal pricing plan for 5$ a month
* CentOS 6.5 (32 bit)
* FQDN: RoR01.HVboom.ch (living on 188.226.165.110)

## Doing the basic setup to secure the VPS and install the basics:
* Follow the instructions for the [Initial Server Setup](https://digitalocean.com/community/articles/initial-server-setup-with-centos-6)
* Update everything to the latest package versions: `sudo yum update`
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
* Running the SSH agent automatically
```Bash
# file $HOME/.ssh_agent
SSH_ENV="$HOME/.ssh/environment"

function start_agent {
    echo "Initialising new SSH agent..."
    /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
    echo succeeded
    chmod 600 "${SSH_ENV}"
    . "${SSH_ENV}" > /dev/null
    /usr/bin/ssh-add;
}

# Source SSH settings, if applicable
if [ -f "${SSH_ENV}" ]; then
    . "${SSH_ENV}" > /dev/null
    #ps ${SSH_AGENT_PID} doesn't work under cywgin
    ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
        start_agent;
    }
else
    start_agent;
fi
```

```Bash
# file $HOME/.bashrc
# Start the SSH agent for GitHub
if [ -f .ssh_agent ]; then
        . .ssh_agent
fi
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