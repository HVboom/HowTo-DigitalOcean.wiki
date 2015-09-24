## Description

> Version Control on your Server.

> * Manage Git repositories with fine grained access controls that keep your code secure
> * Perform code reviews and enhance collaboration with merge requests
> * Each project can also have an issue tracker and a wiki
> * Used by more than 100,000 organizations, GitLab is the most popular solution to manage Git repositories on-premises
> * Completely free and open source (MIT Expat license)
> * Powered by [Ruby on Rails](Rails)

> :speech_balloon: copied from the _GitLab Community Edition_ page

* [GitLab Community Edition](https://gitlab.com/gitlab-org/gitlab-ce)
* [Homepage](https://about.gitlab.com)
* [GitLab Public Wiki](https://github.com/gitlabhq/gitlab-public-wiki/wiki)
* [GitHub](https://github.com/gitlabhq/gitlabhq)


## Setup

* Ideas taken from following resources:
    * [Installation from source](https://github.com/gitlabhq/gitlabhq/blob/master/doc/install/installation.md)
    * [GitLab recipe FreeBSD 10](https://gitlab.com/gitlab-org/gitlab-recipes/blob/master/install/freebsd/freebsd-10.md)
    * [Unofficial Installation Guides](https://github.com/gitlabhq/gitlab-public-wiki/wiki/Unofficial-Installation-Guides)
        * [GitLab 7](https://blog.assemblyco.de/installing-gitlab-on-freebsd-10)
        * [GitLab 7 - portuguese](http://luizgustavo.pro.br/blog/2014/08/21/instalacao-gitlab-no-freebsd)
        * [GitLab 6](https://github.com/chadliu23/Installation-guide-for-GitLab6-on-Freebsd)
    * [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-gitlab-as-your-very-own-private-github-clone)
    * [Apache configuration](https://gitlab.com/gitlab-org/gitlab-recipes/tree/master/web-server/apache)

### Prerequisites

* Installed software packages
    * [[Apache]] and [[Phusion Passenger]]
    * [[MySQL]] and [[phpMyAdmin]]
    * [[Git]]
    * [[RVM]] and [[Ruby]] installed for the _git_ user
    * [[Redis]]

* Add _git_ user to the _redis_ group to be able to write to the redis socket _/var/run/redis/redis.sock_: `sudo pw groupmod redis -m git`

* Create a MySQL user for the _GitLab_ data base using phpMyAdmin interface

    [[images/phpMyAdmin_AddGitLabUser.png]]



### Clone [GitLab](https://gitlab.com/gitlab-org/gitlab-ce.git) branch 7-14-stable:

```Bash
# Login as user git
cd $HOME
git clone https://gitlab.com/gitlab-org/gitlab-ce.git -b 7-14-stable gitlab
```

> **Attention**

> Change ruby version before you enter the _gitlab_ directory. Otherwise the version 2.1.6 will be installed automatically!

> `vi $HOME/gitlab/.ruby-version`


### Prepare necessary configuration files

1. GitLab - _/home/git/gitlab/config/gitlab.yml_:

    ```Yaml
    ...

     ## GitLab settings
    gitlab:
      ## Web server settings (note: host is the FQDN, do not include http://)
      host: gitlab.hvboom.net
      port: 80 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
      https: false # Set to true if using HTTPS, see installation.md#using-https for additional HTTPS configuration details

    ...

      ## Email settings
      # Uncomment and set to false if you need to disable email sending from GitLab (default: true)
      # email_enabled: true
      # Email address used in the "From" field in mails sent by GitLab
      email_from: GitLab@HVboom.net
      email_display_name: GitLab
      email_reply_to: noreply@HVboom.net

    ...

    ## Git settings
    # CAUTION!
    # Use the default values unless you really know what you are doing
    git:
      bin_path: /usr/local/bin/git

    ...

    rack_attack:
      git_basic_auth:
        # Rack Attack IP banning enabled
        enabled: true
        #
        # Whitelist requests from 127.0.0.1 for web proxies (NGINX/Apache) with incorrect headers
        ip_whitelist: ["127.0.0.1"]
        #
        # Limit the number of Git HTTP authentication attempts per IP
        maxretry: 10
        #
        # Reset the auth attempt counter per IP after 60 seconds
        findtime: 60
        #
        # Ban an IP for one hour (3600s) after too many auth attempts
        bantime: 3600

    ...
    ```

2. Rack attack - _/home/git/gitlab/config/initializers/rack_attack.rb_

    Defaults in the example file are fine: `cp rack_attack.rb.example rack_attack.rb`

3. Redis - _/home/git/gitlab/config/resque.yml_

    Defaults in the example file are fine: `cp resque.yml.example resque.yml`

4. MySQL - _/home/git/gitlab/config/database.yml_:

    Use the provided example file as base: `cp database.yml.mysql database.yml`

    ```Yaml
    #
    # PRODUCTION
    #
    production:
      adapter: mysql2
      encoding: utf8mb4
      collation: utf8mb4_unicode_ci
      reconnect: false
      database: GitLab
      pool: 10
      username: GitLab
      password: <secure password>
      # host: localhost
      # socket: /tmp/mysql.sock

    ...
    ```

5. Miscellaneous

    ```Bash
    # Configure Git global settings for git user, used when editing via web editor
    git config --global core.autocrlf input
    ```

6.  Mail (optional) - _/home/git/gitlab/config/initializers/smtp_settings.rb_:

    > Attention: TODO - [[SMTP]] setup

    ```Ruby
    # To enable smtp email delivery for your GitLab instance do the following:
    # 1. Rename this file to smtp_settings.rb
    # 2. Edit settings inside this file
    # 3. Restart GitLab instance
    #
    # For full list of options and their values see http://api.rubyonrails.org/classes/ActionMailer/Base.html
    #
    # If you change this file in a Merge Request, please also create a Merge Request on https://gitlab.com/gitlab-org/omnibus-gitlab/merge_requests
    
    if Rails.env.production?
      Gitlab::Application.config.action_mailer.delivery_method = :smtp
    
      ActionMailer::Base.smtp_settings = {
        address: "mail.hvboom.net",
        port: 456,
        user_name: "smtp",
        password: <secure password>,
        domain: "gitlab.hvboom.net",
        authentication: :login,
        enable_starttls_auto: true,
        openssl_verify_mode: 'peer' # See ActionMailer documentation for other possible options
      }
    end
    ```

### Setup necessary run-time directories

```Bash
cd $HOME
# mkdir repositories  && chmod u=rwx,g=rws,o= repositories # not necessary anymore, it will be setup, when installing the GitLab shell
mkdir gitlab-satellites && chmod u=rwx,g=rx,o= gitlab-satellites
```


### Bootstrap GitLab

0. Missing development packages

    ```Bash
    # necessary for gem: Rugged
    sudo pkg install cmake
    ```

1. Install the GEMs

    ```Bash
    cd $HOME/gitlab
    # use newest GEM versions
    mv Gemfile.lock _Gemfile.lock
    gem install bundler

    # I use MySQL (not PostgreSQL) and Phusion Passenger (not Unicorn)
    bundle install --deployment --without development test kerberos postgres unicorn
    ```

2. Install GitLab shell

    ```Bash
    bundle exec rake gitlab:shell:install REDIS_URL=unix:/var/run/redis/redis.sock RAILS_ENV=production
    ```

    * Change GitLab url in the configuration: _/home/git/gitlab-shell/config.yml_

        ```Yaml
        ---
        user: git
        gitlab_url: http://gitlab.hvboom.net/
        http_settings:
          self_signed_cert: false
        repos_path: "/home/git/repositories/"
        auth_file: "/home/git/.ssh/authorized_keys"
        redis:
          bin: "/usr/local/bin/redis-cli"
          namespace: resque:gitlab
          socket: "/var/run/redis/redis.sock"
        log_level: INFO
        audit_usernames: false
        ```

3. Install GitLab

    ```Bash
    bundle exec rake gitlab:setup RAILS_ENV=production GITLAB_ROOT_PASSWORD=<secure password>
    # Type 'yes' to create the database tables.
    # When done you see 'Administrator account created:'
    ```

4. Compile assets

    ```Bash
    bundle exec rake assets:precompile RAILS_ENV=production
    ```

5. Adjust file and directory access rights

    ```Bash
    # Fix the access to the repositories
    sudo chmod -R ug+rwX,o-rwx /home/git/repositories/
    sudo chmod -R ug-s /home/git/repositories/
    sudo find /home/git/repositories/ -type d -print0 | sudo xargs -0 chmod g+s

    # Fix the access to the satellites
    chmod u=rwx,g=rx,o= /home/git/gitlab-satellites

    # Fix the access to the public directory, that Apache can serve the static files, e.g. the stylesheets etc.
    chmod chmod o+x /home/git
    chmod chmod o+x /home/git/gitlab
    chmod chmod o+x /home/git/gitlab/public
    chmod chmod o+x /home/git/gitlab/public/assets
    chmod chmod -R o+rX /home/git/gitlab/public/assets/*
    ```

6. Configurate [Sidekiq](https://github.com/mperham/sidekiq/wiki)

    * Create a start script _/usr/local/etc/rc.d/sidekiq_:

        ```Bash
        #!/bin/sh
        #

        # PROVIDE: sidekiq
        # REQUIRE: LOGIN
        # BEFORE:  securelevel
        # KEYWORD: shutdown

        # Add the following line to /etc/rc.conf to enable `sidekiq':
        #
        #sidekiq_enable="YES"
        #

        . /etc/rc.subr

        name="sidekiq"
        rcvar="${name}_enable"

        extra_commands="start_no_deamonize killall load_ok"

        command="RAILS_ENV=production /home/git/gitlab/bin/background_jobs"
        pidfile="/home/git/gitlab/tmp/pids/$name.pid"

        # read configuration and set defaults
        load_rc_config "$name"
        : ${sidekiq_enable:="NO"}
        : ${sidekiq_user:="git"}
        : ${sidekiq_group:="git"}
        : ${sidekiq_directory:=/home/git/gitlab}

        run_rc_command "$1"
        ```

    * Enable service on startup: `sudo sysrc sidekiq_enable=yes`
    * Start service: `sudo service sidekiq restart`

7. Configurate Apache

    * Activating a [virtual host](Apache#activate-gitlab) to serve the GitLab application, by creating a dedicated configuration file. (No direct manipulation of the Apache configuration)
    * Be sure to restart Apache `sudo service apache24 restart`

8. Check setup

    * GitLab shell: `/home/git/gitlab-shell/bin/check` or `cd /home/git/gitlab && bundle exec rake gitlab:gitlab_shell:check RAILS_ENV=production`
    * GitLab environment: `cd /home/git/gitlab && bundle exec rake gitlab:env:info RAILS_ENV=production`
    * GitLab application: `cd /home/git/gitlab && bundle exec rake gitlab:app:check RAILS_ENV=production`
        * Error on _init script_ can be ignored, because we use [[Phusion Passenger]] to run the application
    * GitLab sidekiq: `cd /home/git/gitlab && bundle exec rake gitlab:sidekiq:check RAILS_ENV=production`
    * GitLab: `cd /home/git/gitlab && bundle exec rake gitlab:check RAILS_ENV=production`


## TODO

* Secure _git_ user
* Setup HTTPS
* Define _logrotate_ for GitLab and Phusion Passenger log files