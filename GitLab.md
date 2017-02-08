## Description

> Version Control on your Server.

> * Manage Git repositories with fine grained access controls that keep your code secure
> * Perform code reviews and enhance collaboration with merge requests
> * Each project can also have an issue tracker and a wiki
> * Used by more than 100,000 organizations, GitLab is the most popular solution to manage Git repositories on-premises
> * Completely free and open source (MIT Expat license)
> * Powered by [[Ruby On Rails]]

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
    * [[Postfix]]
    * [[Apache]] and [[Phusion Passenger]]
    * [[MySQL]] and [[phpMyAdmin]]
    * [[Git]]
    * [[RVM]] and [[Ruby]] installed for the _git_ user
    * [[Redis]]

* Add _git_ user to the _redis_ group to be able to write to the redis socket _/var/run/redis/redis.sock_: `sudo pw groupmod redis -m git`
* Add _git_ user to the _www_ group that [[Apache]] can read the application configurations: `sudo pw groupmod www -m git`

* Create a MySQL user for the _GitLab_ data base using phpMyAdmin interface

    [[images/phpMyAdmin_AddGitLabUser.png]]

* Change the collation for the _GitLab_ data base to `utf8mb4_unicode_ci`


### Login as _git_ user


### Clone [GitLab](https://gitlab.com/gitlab-org/gitlab-ce) branch 8-16-stable:

```Bash
# Allow Apache to reach GitLab
cd $HOME
chmod o+rx $HOME

mkdir gitlab
chgrp www gitlab
cd $HOME/gitlab
git clone https://gitlab.com/gitlab-org/gitlab-ce.git -b 8-16-stable .
```


### Prepare necessary configuration files

1. GitLab - _$HOME/gitlab/config/gitlab.yml_ - `cp $HOME/gitlab/config/gitlab.yml.example $HOME/gitlab/config/gitlab.yml`:

    ```Yaml
    ...

     ## GitLab settings
    gitlab:
      ## Web server settings (note: host is the FQDN, do not include http://)
      host: gitlab.hvboom.org
      port: 80 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
      https: false # Set to true if using HTTPS, see installation.md#using-https for additional HTTPS configuration details

    ...

      ## Email settings
      # Uncomment and set to false if you need to disable email sending from GitLab (default: true)
      # email_enabled: true
      # Email address used in the "From" field in mails sent by GitLab
      email_from: GitLab@HVboom.org
      email_display_name: GitLab
      email_reply_to: noreply@HVboom.org

    ...

    # ATTENTION: no symbolic linked directories allowed
    satellites:
      path: /usr/home/git/gitlab-satellites/

    repositories:
      storages: # You must have at least a `default` storage path.
        default: /usr/home/git/repositories/

    ...

    # ATTENTION: no symbolic linked directories allowed
    gitlab_shell:
      path: /usr/home/git/gitlab-shell/
      hooks_path: /usr/home/git/gitlab-shell/hooks/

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

    a. *Optional* setup [GitHub](https://github.com/settings/developers) credentials to import repositories directly (see [GitHub integration](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/integration/github.md))

    ```Yaml
    ...

    ## OmniAuth settings
    omniauth:
      # Allow login via Twitter, Google, etc. using OmniAuth providers
      enabled: true

    ...

      # CAUTION!
      # This allows users to login without having a user account first. Define the allowed providers
      # using an array, e.g. ["saml", "twitter"], or as true/false to allow all providers or none.
      # User accounts will be created automatically when authentication was successful.
      allow_single_sign_on: ["github"] 

    ...

      providers:
        # - { name: 'google_oauth2', 
        #     label: 'Google',
        #     app_id: 'YOUR_APP_ID', 
        #     app_secret: 'YOUR_APP_SECRET',
        #     args: { access_type: 'offline', approval_prompt: '' } }
        # - { name: 'twitter', 
        #     app_id: 'YOUR_APP_ID', 
        #     app_secret: 'YOUR_APP_SECRET' }
        - { name: 'github', 
            label: 'GitHub',
            app_id: '<Client ID>',
            app_secret: '<Client Secret>',
            args: { scope: 'user:email' } }
    ...
    ```

2. Rack attack - _$HOME/gitlab/config/initializers/rack_attack.rb_

    Defaults in the example file are fine: `cp $HOME/gitlab/config/initializers/rack_attack.rb.example $HOME/gitlab/config/initializers/rack_attack.rb`

3. Redis - _$HOME/gitlab/config/resque.yml_

    Defaults in the example file are fine: `cp $HOME/gitlab/config/resque.yml.example $HOME/gitlab/config/resque.yml`

4. MySQL - _$HOME/gitlab/config/database.yml_:

    Use the provided example file as base: `cp $HOME/gitlab/config/database.yml.mysql $HOME/gitlab/config/database.yml`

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

6.  Mail - _$HOME/gitlab/config/initializers/smtp_settings.rb_ - `cp $HOME/gitlab/config/initializers/smtp_settings.rb.sample $HOME/gitlab/config/initializers/smtp_settings.rb`:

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
        address: "localhost",
        port: 25,
        domain: "Dev.HVboom.net"
      }
    end
    ```

### Setup necessary run-time directories

```Bash
cd $HOME
mkdir gitlab-satellites && chmod ug=rwx,o= gitlab-satellites
mkdir repositories && chmod ug=rwx,o= repositories
```


### Bootstrap GitLab

0. Missing development packages

    ```Bash
    # necessary for gem: Rugged
    sudo pkg install gmake
    sudo pkg install cmake
    sudo pkg install pkgconf
    ```

1. Install the GEMs

    ```Bash
    # set bundler options (http://bundler.io/v1.3/man/bundle-config.1.html) using
    #    MySQL (not PostgreSQL) and Phusion Passenger (not Unicorn)
    mkdir -p $HOME/gitlab/.bundle && touch $HOME/gitlab/.bundle/config
    echo "---"                                                        >> $HOME/gitlab/.bundle/config
    echo "BUNDLE_WITHOUT: development:test:kerberos:postgres:unicorn" >> $HOME/gitlab/.bundle/config
    echo "BUNDLE_WITH: mysql"                                         >> $HOME/gitlab/.bundle/config
    echo "BUNDLE_FROZEN: '1'"                                         >> $HOME/gitlab/.bundle/config
    echo "BUNDLE_PATH: vendor/bundle"                                 >> $HOME/gitlab/.bundle/config
    echo "BUNDLE_DISABLE_SHARED_GEMS: '1'"                            >> $HOME/gitlab/.bundle/config

    cd $HOME/gitlab      # probably start ruby and bundler installation, if .rvmrc exists
    gem install bundler  # if not installed automatically

    bundle install   # --without development test kerberos postgres unicorn - these options are already set in .bundle/config
    ```

    >❗Excecuting _rake_ tasks with `bundle exec` seems not to read the configuration file. Therefore the _mysql_ group has to be activated manually in the _Gemfile_. 

2. Install GitLab shell

    ```Bash
    cd $HOME/gitlab
    bundle exec rake gitlab:shell:install REDIS_URL=unix:/var/run/redis/redis.sock RAILS_ENV=production
    chgrp -R www $HOME/gitlab-shell
    ```

    * Check shell configuration: _$HOME/gitlab-shell/config.yml_

        >❗**Attention**

        > It is **not** allowed to have a symbolic link as the _repos_path_. Therefore
        > instead of using _$HOME/git/repositories/_ you have to use _/usr/home/git/repositories/_

        > See GitLab [Trouble-Shooting-Guide](https://github.com/gitlabhq/gitlab-public-wiki/wiki/Trouble-Shooting-Guide#gitlab-shell) 

        ```Yaml
        ---
        user: git
        gitlab_url: http://GitLab.HVboom.net/
        http_settings:
          self_signed_cert: false
        auth_file: "/usr/home/git/.ssh/authorized_keys"
        redis:
          bin: "/usr/local/bin/redis-cli"
          namespace: resque:gitlab
          socket: "/var/run/redis/redis.sock"
        log_level: INFO
        audit_usernames: false
        ```

3. Adjust fixture for administrator user _$HOME/gitlab/db/fixtures/production/001_admin.rb_:

    ```Yaml
    user_args = {
      email:    ENV['GITLAB_ROOT_EMAIL'].presence || 'GitLab@HVboom.ch',
      name:     'GitLab',
      username: 'root',
      admin:    true
    }
    ...
    ```

4. Install GitLab

    ```Bash
    cd $HOME/gitlab
    bundle exec rake gitlab:setup RAILS_ENV=production GITLAB_ROOT_PASSWORD=<secure password>
    # Type 'yes' to create the database tables.
    # When done you see 'Administrator account created:'
    ```

5. Compile assets

    ```Bash
    cd $HOME/gitlab
    bundle exec rake assets:precompile RAILS_ENV=production
    ```

6. Adjust file and directory access rights
 
    ```Bash
    # Fix the access to the repositories
    chmod -R ug+rwX,o= $HOME/repositories/
    chmod -R ug-s $HOME/repositories/
    find $HOME/repositories/ -type d -print0 | xargs -0 chmod g+s

    # Fix the access to the satellites
    chmod -R ug+rwX,o= $HOME/gitlab-satellites

    # create upload directory
    mkdir -m 700 $HOME/gitlab/public/uploads
    mkdir -m 700 $HOME/gitlab/public/uploads/tmp
    ```

7. Configurate [Sidekiq](https://github.com/mperham/sidekiq/wiki)

    * Create a start script _/usr/local/etc/rc.d/sidekiq_:

        ```Bash
        #!/bin/sh
        # 
        # Sidekiq
        
        # Based on https://gist.github.com/denvazh/5588936 written by Denis Vazhenin <denis.vazhenin@me.com>
        # Remove everything but the Sidekiq part
        
        # PROVIDE: sidekiq
        # REQUIRE: redis mysql
        # KEYWORD: shutdown
        #
        # Requirements:
        # 
        # Before using this script, please install gitlab using guidelines from here:
        # https://github.com/gitlabhq/gitlabhq/blob/master/doc/install/installation.md
        #
        # This file should be placed to: /usr/local/etc/rc.d/sidekiq
        #
        # Add the following lines to /etc/rc.conf to enable sidekiq:
        #
        # Required:
        # sidekiq_enable="YES"
        #
        # Optional:
        # sidekiq_chdir
        # sidekiq_user
        # sidekiq_env
        
        . /etc/rc.subr
        
        name="sidekiq"
        rcvar="${name}_enable"
        
        extra_commands="status restart"
        
        ###############################################################################
        # Set default values (overrides should be placed in /etc/rc.conf )
        ###############################################################################
        
        load_rc_config $name
        : ${sidekiq_enable:=NO}
        : ${sidekiq_user:=git}
        : ${sidekiq_group:=git}
        : ${sidekiq_chdir:=/home/${sidekiq_user}/gitlab}
        : ${sidekiq_env:=production}
        : ${sidekiq_log:=/var/log/${name}.log}
        
        required_dirs="${sidekiq_chdir}"
        
        _grep=`command -v grep >/dev/null 2>&1 && command -v grep`
        _pgrep=`command -v pgrep >/dev/null 2>&1 && command -v pgrep`
        _ps=`command -v ps >/dev/null 2>&1 && command -v ps`
        _wc=`command -v wc >/dev/null 2>&1 && command -v wc`
        _printf=`command -v printf >/dev/null 2>&1 && command -v printf`
        _mkdir=`command -v mkdir >/dev/null 2>&1 && command -v mkdir`
        
        # _bundle=/usr/local/bin/bundle
        # _bundle=/home/git/.rvm/gems/ruby-2.2.1/bin/bundle
        _bundle=`/usr/bin/su - git -c "cd ${sidekiq_chdir} >/dev/null 2>&1 && command -v bundle >/dev/null 2>&1 && command -v bundle"`
        
        PID_PATH="${sidekiq_chdir}/tmp/pids"
        pidfile="${PID_PATH}/${name}.pid"
        STOP_SIDEKIQ="RAILS_ENV=${sidekiq_env} ${_bundle} exec rake ${name}:stop"
        START_SIDEKIQ="RAILS_ENV=${sidekiq_env} ${_bundle} exec rake ${name}:start"
        
        start_cmd="${name}_start"
        stop_cmd="${name}_stop"
        restart_cmd="${name}_restart"
        status_cmd="${name}_status"
        
        ###############################################################################
        # Helper functions
        ###############################################################################
        
        __pid=0
        __status=0
        
        
        sidekiq_findbundler(){
          _bundle=sidekiq_execute "cd ${sidekiq_chdir} >/dev/null 2>&1 command -v bundle >/dev/null 2>&1 && command -v bundle"
        
          if [ x"${_bundle}" = x ]; then
            $_printf 'Unable to find %s command' 'bundle'
            exit 1
          fi
        }
        
        sidekiq_execute(){
          # ${_printf} '  Execute %s ...\n' "$1"
          # use - option to setup full environment
          /usr/bin/su - ${sidekiq_user} -c "$1"
        }
        
        sidekiq_check_if_running(){
          # checking if bundle gem is installed before doing anything
          #sidekiq_findbundler
        
          # check if sidekiq process is already running
          if [ -f $pidfile ]; then
            __pid=`${_pgrep} -F $pidfile 2>/dev/null`
        
            if [ x"${__pid}" != x ]; then
              __status=`${_ps} auxww | ${_grep} ${__pid} | ${_grep} -v "grep" | ${_wc} -l`
            else
              __pid=0
            fi
          else
            __pid=0
            __status=0
          fi 
        }
        
        sidekiq_check_if_root(){
          if [ `id -u` -ne 0 ]; then
            ${_printf} 'Must be a root user (current is %s)\n' `whoami`
            exit 1
          fi
        }
        
        ###############################################################################
        # Public functions
        ###############################################################################
        
        sidekiq_prestart_check(){
          sidekiq_check_if_running
        
          # if process is already running, exit with code 1
          if [ ${__pid} -ne 0 ] && [ ${__status} -ne 0 ]; then
            ${_printf} '%s is already running...pid is %s\n' ${name} ${__pid}
            exit 1
          fi
        
          sidekiq_check_if_root
        }
        
        sidekiq_prestop_check(){
          sidekiq_check_if_running
        
          # if process is not running, exit with code 1
          if [ ${__pid} -eq 0 ] && [ ${__status} -eq 0 ]; then
            ${_printf} '%s not started\n' ${name}
            exit 1
          fi
        
          sidekiq_check_if_root
        }
        
        sidekiq_start(){
          sidekiq_prestart_check
        
          ${_printf} 'Start %s service...\n' ${name} | tee -a ${sidekiq_log}
          sidekiq_execute "cd ${sidekiq_chdir} >/dev/null 2>&1 && ${_mkdir} -p $PID_PATH && $START_SIDEKIQ &"
        
          sidekiq_status
        }
        
        sidekiq_stop(){
          sidekiq_prestop_check
        
          ${_printf} 'Stop %s service...\n' ${name} | tee -a ${sidekiq_log}
          sidekiq_execute "cd ${sidekiq_chdir} >/dev/null 2>&1 && ${_mkdir} -p $PID_PATH && $STOP_SIDEKIQ &"
        
          sidekiq_status
        }
        
        sidekiq_restart(){
          sidekiq_check_if_root
        
          cd ${sidekiq_chdir} >/dev/null 2>&1
          ${_printf} 'Restarting %s service...\n' ${name} | tee -a ${sidekiq_log}
        
          sidekiq_check_if_running
        
          # check if background task manager sidekiq is running, if not then don't kill it 
          if [ ${__pid} -ne 0 ] && [ ${__status} -ne 0 ]; then
            sidekiq_stop
          fi
        
          # start services normally
          sidekiq_start
          ${_printf} 'Service %s restarted.\n' ${name} | tee -a ${sidekiq_log}
        }
        
        sidekiq_status(){
          # wait to be sure services have enough time to start or stop
          echo -n "Get process status "
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .;
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .;
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .;
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .;
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .;
          sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo -n .; sleep 1; echo .;
        
          sidekiq_check_if_running
        
          # checking if gitlab sidekiq service is running
          if [ ${__pid} -ne 0 ] && [ ${__status} -ne 0 ]; then
            ${_printf} '%s service sidekiq is running with pid %s\n' ${name} ${__pid} | tee -a ${sidekiq_log}
          else
            ${_printf} '%s service sidekiq is not running\n' ${name} | tee -a ${sidekiq_log}
          fi
        }
        
        PATH="${PATH}:/usr/local/bin"
        
        run_rc_command "$1"
        ```

    * Enable service on startup: `sudo sysrc sidekiq_enable=yes`
    * Start service: `sudo service sidekiq restart`

8. Configurate Apache

    * Activating a [virtual host](Apache#activate-gitlab) to serve the GitLab application, by creating a dedicated configuration file. (No direct manipulation of the Apache configuration)
    * Be sure to restart Apache `sudo service apache24 restart`

9. Check setup

    * GitLab shell: `$HOME/gitlab-shell/bin/check` or `cd $HOME/gitlab && bundle exec rake gitlab:gitlab_shell:check RAILS_ENV=production`
    * GitLab environment: `cd $HOME/gitlab && bundle exec rake gitlab:env:info RAILS_ENV=production`
    * GitLab application: `cd $HOME/gitlab && bundle exec rake gitlab:app:check RAILS_ENV=production`
        * Error on _init script_ can be ignored, because we use [[Phusion Passenger]] to run the application
    * GitLab sidekiq: `sudo service sidekiq status`

10. Secure _git_ user (see [[Git]])


## Troubleshooting

### Wrong environment setup

* Accessing web page _gitlab.hvboom.org_:

  > env: bash: No such file or directory

**Cause**: [[Phusion Passenger]] is not able to access all environment settings

**Solution**:

1. Check the _PATH_ variable settings in _$HOME/.profile_:

    ```Bash
    if [ `echo "$PATH" | grep -c "/usr/local/bin"` == 0 ] 
    then
      export PATH="$PATH:/usr/local/bin" # Add standard commands to PATH
    fi
    
    if [ `echo "$PATH" | grep -c "/usr/local/share/bin"` == 0 ] 
    then
      export PATH="$PATH:/usr/local/share/bin" # Add shared commands to PATH
    fi
    
    if [ `echo "$PATH" | grep -c "$HOME/.rvm/bin"` == 0 ] 
    then
      export PATH="$PATH:$HOME/.rvm/bin" # Add RVM to PATH for scripting
    fi
    ```


### Permission denied

* Accessing web page _gitlab.hvboom.net_:

  > Forbidden

  > You don't have permission to access / on this server.

* Apache log file _/var/log/http-error.log_:

  > AH01276: Cannot serve directory /home/git/gitlab/public/: No matching DirectoryIndex (none) found, and server-generated directory index forbidden by Options directive

**Cause**: [[Phusion Passenger]] is not able to read file _$HOME/gitlab/config.ru_ and therefore do not switch the user to run the [[Ruby On Rails]] application as user _git_

**Solution**:

1. Change permission to allow user _www_ to access _$HOME/gitlab/config.ru_:

    ```Bash
    chmod o+rX $HOME $HOME/gitlab $HOME/gitlab/config.ru
    ```

2. If you still get the permission denied error, you can test the accessibility by linking the file into the public directory

    ```Bash
    ln -s $HOME/gitlab/config.ru $HOME/gitlab/public/index.html
    ```

    If you do see the content of the _config.ru_ file in your browser, than the permissions are Ok.

    Alternatively you could check with: `sudo -u www /usr/local/share/bin/check-permissions /home/git/gitlab/config.ru`



### Create DB error
  ❗_utf8mb4_ character encoding works with MySQL 5.7, with following settings:

  * innodb_large_prefix=on
  * innodb_file_format=barracuda
  * innodb_file_per_table=on


  > ActiveRecord::StatementInvalid: Mysql2::Error: Specified key was too long; max key length is 767 bytes: CREATE  INDEX `index_audit_events_on_entity_id_and_entity_type` USING btree ON `audit_events` (`entity_id`, `entity_type`)

**Cause**: This error occurs, because I use _utf8mb4_ character encoding for the MySQL data base (see [MySQL Charset Unicode Upgrading](http://dev.mysql.com/doc/refman/5.7/en/charset-unicode-upgrading.html))

1. **Solution**: - **not working in Rails 4.2.4** - Restrict the length of attribute _entity_type_ used for the index `add_index :audit_events, [:entity_id, :entity_type], length: {entity_type: 128}` in the migration file _$HOME/gitlab/db/migrate/20141118150935_add_audit_event.rb_ and the db schema _$HOME/gitlab/db/schema.rb_.

2. **Solution**: If you want to stick to _utf8mb4_ character encoding - **I personally skip this requirement**. Restrict the length of attribute _entity_type_ used for the index in the db schema file _$HOME/gitlab/db/schema.rb_.

    ```SQL
    ...
    execute "CREATE  INDEX `index_audit_events_on_entity_id_and_entity_type` USING btree ON `audit_events` (`entity_id`, `entity_type`(128))"
    execute "CREATE  INDEX `index_audit_events_on_type` USING btree ON `audit_events` (`type`(128))"
    ...
    execute "CREATE  INDEX `index_ci_commits_on_project_id_and_sha` USING btree ON `ci_commits` (`project_id`, `sha`(128))"
    execute "CREATE  INDEX `index_ci_commits_on_sha` USING btree ON `ci_commits` (`sha`(128))"
    ...
    execute "CREATE  INDEX `index_ci_sessions_on_session_id` USING btree ON `ci_sessions` (`session_id`(128))"
    ...
    execute "CREATE UNIQUE INDEX `ci_taggings_idx` USING btree ON `ci_taggings` (`tag_id`, `taggable_id`, `taggable_type`(50), `context`(50), `tagger_id`, `tagger_type`(50))    "
    execute "CREATE INDEX `index_ci_taggings_on_taggable_id_and_taggable_type_and_context` USING btree ON `ci_taggings` (`taggable_id`, `taggable_type`(50), `context`(50))"
    ...
    execute "CREATE UNIQUE INDEX `index_ci_tags_on_name` USING btree ON `ci_tags` (`name`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_emails_on_email` USING btree ON `emails` (`email`(128))"
    ...
    execute "CREATE INDEX `index_events_on_target_type` USING btree ON `events` (`target_type`(128))"
    ...
    execute "CREATE INDEX `index_issues_on_title` USING btree ON `issues` (`title`(128))"
    ...
    execute "CREATE INDEX `index_label_links_on_target_id_and_target_type` USING btree ON `label_links` (`target_id`, `target_type`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_members_on_invite_token` USING btree ON `members` (`invite_token`(128))"
    execute "CREATE INDEX `index_members_on_source_type` USING btree ON `members` (`source_type`(128))"
    execute "CREATE INDEX `index_members_on_type` USING btree ON `members` (`type`(128))"
    ...
    execute "CREATE INDEX `index_merge_requests_on_source_branch` USING btree ON `merge_requests` (`source_branch`(128))"
    execute "CREATE INDEX `index_merge_requests_on_target_branch` USING btree ON `merge_requests` (`target_branch`(128))"
    execute "CREATE INDEX `index_merge_requests_on_title` USING btree ON `merge_requests` (`title`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_namespaces_on_name` USING btree ON `namespaces` (`name`(128))"
    execute "CREATE UNIQUE INDEX `index_namespaces_on_path` USING btree ON `namespaces` (`path`(128))"
    execute "CREATE INDEX `index_namespaces_on_type` USING btree ON `namespaces` (`type`(128))"
    ...
    execute "CREATE INDEX `index_notes_on_commit_id` USING btree ON `notes` (`commit_id`(128))"
    execute "CREATE INDEX `index_notes_on_noteable_id_and_noteable_type` USING btree ON `notes` (`noteable_id`, `noteable_type`(128))"
    execute "CREATE INDEX `index_notes_on_noteable_type` USING btree ON `notes` (`noteable_type`(128))"
    execute "CREATE INDEX `index_notes_on_project_id_and_noteable_type` USING btree ON `notes` (`project_id`, `noteable_type`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_oauth_access_grants_on_token` USING btree ON `oauth_access_grants` (`token`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_oauth_access_tokens_on_refresh_token` USING btree ON `oauth_access_tokens` (`refresh_token`(128))"
    execute "CREATE UNIQUE INDEX `index_oauth_access_tokens_on_token` USING btree ON `oauth_access_tokens` (`token`(128))"
    ...
    execute "CREATE INDEX `index_oauth_applications_on_owner_id_and_owner_type` USING btree ON `oauth_applications` (`owner_id`, `owner_type`(128))"
    execute "CREATE INDEX `index_oauth_applications_on_uid` USING btree ON `oauth_applications` (`uid`(128))"
    ...
    execute "CREATE INDEX `index_sent_notifications_on_reply_key` USING btree ON `sent_notifications` (`reply_key`(128))"
    ...
    execute "CREATE UNIQUE INDEX `subscriptions_user_id_and_ref_fields` USING btree ON `subscriptions` (`subscribable_id`, `subscribable_type`(128), `user_id`)"
    ...
    execute "CREATE UNIQUE INDEX `taggings_idx` USING btree ON `taggings` (`tag_id`, `taggable_id`, `taggable_type`(50), `context`(50), `tagger_id`, `tagger_type`(50))"
    execute "CREATE INDEX `index_taggings_on_taggable_id_and_taggable_type_and_context` USING btree ON `taggings` (`taggable_id`, `taggable_type`(50), `context`(50))"
    ...
    execute "CREATE UNIQUE INDEX `index_tags_on_name` USING btree ON `tags` (`name`(128))"
    ...
    execute "CREATE UNIQUE INDEX `index_users_on_authentication_token` USING btree ON `users` (`authentication_token`(128))"
    execute "CREATE UNIQUE INDEX `index_users_on_confirmation_token` USING btree ON `users` (`confirmation_token`(128))"
    execute "CREATE UNIQUE INDEX `index_users_on_email` USING btree ON `users` (`email`(128))"
    execute "CREATE INDEX `index_users_on_name` USING btree ON `users` (`name`(128))"
    execute "CREATE UNIQUE INDEX `index_users_on_reset_password_token` USING btree ON `users` (`reset_password_token`(128))"
    execute "CREATE INDEX `index_users_on_username` USING btree ON `users` (`username`(128))"
    ```
    

### Seed DB error

    ❗Not an issue with Rails version 4.2.6

> ActiveRecord::RecordInvalid: Validation failed: State is invalid

**Cause**: Gem _state_machine_ does not work with Rails 4.2.4

**Solution**: Change fixture to set the _state_ attribute - `state: :active`


## TODO

* Setup HTTPS
* Define _logrotate_ for GitLab and Phusion Passenger log files