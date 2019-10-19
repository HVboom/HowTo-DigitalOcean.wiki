# GitLab - Package install

```Bash
sudo pkg install gitlab

...

===> Creating groups.
Using existing group 'git'.
===> Creating users
Using existing user 'git'.
Extracting gitlab-10.1.6: 100%
Message from libinotify-20170711_1:

============================================================================

Libinotify functionality on FreeBSD is missing support for

  - detecting a file being moved into or out of a directory within the
    same filesystem
  - certain modifications to a symbolic link (rather than the
    file it points to.)

in addition to the known limitations on all platforms using kqueue(2)
where various open and close notifications are unimplemented.

This means the following regression tests will fail:

Directory notifications:
   IN_MOVED_FROM
   IN_MOVED_TO

Open/close notifications:
   IN_OPEN
   IN_CLOSE_NOWRITE
   IN_CLOSE_WRITE

Symbolic Link notifications:
   IN_DONT_FOLLOW
   IN_ATTRIB
   IN_MOVE_SELF
   IN_DELETE_SELF

Kernel patches to address the missing directory and symbolic link
notifications are available from:

https://github.com/libinotify-kqueue/libinotify-kqueue/tree/master/patches

=============================================================================
You might want to consider increasing the kern.maxfiles tunable if you plan
to use this library for applications that need to monitor activity of a lot
of files.

If the default on your system is too low, add the following line to
/boot/loader.conf, then reboot the system:

    kern.maxfiles="25000"
=============================================================================
Message from postgresql95-client-9.5.10:

The PostgreSQL port has a collection of "side orders":

postgresql-docs
  For all of the html documentation

p5-Pg
  A perl5 API for client access to PostgreSQL databases.

postgresql-tcltk
  If you want tcl/tk client support.

postgresql-jdbc
  For Java JDBC support.

postgresql-odbc
  For client access from unix applications using ODBC as access
  method. Not needed to access unix PostgreSQL servers from Win32
  using ODBC. See below.

ruby-postgres, py-psycopg2
  For client access to PostgreSQL databases using the ruby & python
  languages.

postgresql-plperl, postgresql-pltcl & postgresql-plruby
  For using perl5, tcl & ruby as procedural languages.

postgresql-contrib
  Lots of contributed utilities, postgresql functions and
  datatypes. There you find pg_standby, pgcrypto and many other cool
  things.

etc...
Message from rubygem-webpack-rails-0.9.11:

===>   NOTICE:

This port is deprecated; you may wish to reconsider installing it:

Upstream no longer maintained, use devel/rubygem-webpacker-rails* instead.

It is scheduled to be removed on or after 2018-01-31.
Message from gitlab-10.1.6:

Gitlab was installed successfully.

You now need to set up the various components of Gitlab, so please
follow the instructions in the guide at:

http://gitlab.toco-domains.de/FreeBSD/GitLab-docu/blob/master/install/10.1-freebsd.md

If you just installed an minor upgrade of GitLab please follow
the instructions in the guide at:

http://gitlab.toco-domains.de/FreeBSD/GitLab-docu/blob/master/update/freebsd_patch_versions.md

If you just installed an major upgrade of GitLab, for example you
switched from 9.4.x to 10.1.x, please follow the instructions in the guide at:

http://gitlab.toco-domains.de/FreeBSD/GitLab-docu/blob/master/update/9.4-to-10.1-freebsd.md
```

## GitLab

* Installed in `/usr/local/www/gitlab`

 ❗**Attention** GitLab does not support MySQL

### PostgreSQL

```Bash
sudo pkg install postgresql95-server postgresql95-contrib

...

[1/2] Installing postgresql95-server-9.5.10...
===> Creating groups.
Creating group 'pgsql' with gid '70'.
===> Creating users
Creating user 'pgsql' with uid '70'.

  =========== BACKUP YOUR DATA! =============
  As always, backup your data before
  upgrading. If the upgrade leads to a higher
  minor revision (e.g. 8.3.x -> 8.4), a dump
  and restore of all databases is
  required. This is *NOT* done by the port!

  Press ctrl-C *now* if you need to pg_dump.
  ===========================================
[1/2] Extracting postgresql95-server-9.5.10: 100%
[2/2] Installing postgresql95-contrib-9.5.10...
Extracting postgresql95-contrib-9.5.10: 100%
Message from postgresql95-server-9.5.10:

For procedural languages and postgresql functions, please note that
you might have to update them when updating the server.

If you have many tables and many clients running, consider raising
kern.maxfiles using sysctl(8), or reconfigure your kernel
appropriately.

The port is set up to use autovacuum for new databases, but you might
also want to vacuum and perhaps backup your database regularly. There
is a periodic script, /usr/local/etc/periodic/daily/502.pgsql, that
you may find useful. You can use it to backup and perform vacuum on all
databases nightly. Per default, it performs `vacuum analyze'. See the
script for instructions. For autovacuum settings, please review
~pgsql/data/postgresql.conf.

If you plan to access your PostgreSQL server using ODBC, please
consider running the SQL script /usr/local/share/postgresql/odbc.sql
to get the functions required for ODBC compliance.

Please note that if you use the rc script,
/usr/local/etc/rc.d/postgresql, to initialize the database, unicode
(UTF-8) will be used to store character data by default.  Set
postgresql_initdb_flags or use login.conf settings described below to
alter this behaviour. See the start rc script for more info.

To set limits, environment stuff like locale and collation and other
things, you can set up a class in /etc/login.conf before initializing
the database. Add something similar to this to /etc/login.conf:
---
postgres:\
	:lang=en_US.UTF-8:\
	:setenv=LC_COLLATE=C:\
	:tc=default:
---
and run `cap_mkdb /etc/login.conf'.
Then add 'postgresql_class="postgres"' to /etc/rc.conf.

======================================================================

To initialize the database, run

  /usr/local/etc/rc.d/postgresql initdb

You can then start PostgreSQL by running:

  /usr/local/etc/rc.d/postgresql start

For postmaster settings, see ~pgsql/data/postgresql.conf

NB. FreeBSD's PostgreSQL port logs to syslog by default
    See ~pgsql/data/postgresql.conf for more info

======================================================================

To run PostgreSQL at startup, add
'postgresql_enable="YES"' to /etc/rc.conf
Message from postgresql95-contrib-9.5.10:

The PostgreSQL contrib utilities have been installed. Please see
/usr/local/share/doc/postgresql/contrib/README
for more information.
```

* Setting UTF8 as system default - see [FreeBSD UTF8](https://www.b1c1l1.com/blog/2011/05/09/using-utf-8-unicode-on-freebsd/)
* Make the described changes to _/etc/login.conf_ and _/etc/rc.conf_
* Change the default shell to `/usr/local/bin/bash` for the newly created _pqsql_ user: `sudo vipw -d /etc`
* Initialize DB: `sudo service postgresql initdb` and `sudo service postgresql start`
* Setup _GitLab_ database
```Bash
# ATTENTION: for first installation superuser rights are needed; after installation this should be removed!
psql -d template1 -U pgsql -c "CREATE USER git CREATEDB SUPERUSER PASSWORD '<secure password>';"

# Create the GitLab production database & grant all privileges on database
psql -d template1 -U pgsql -c "CREATE DATABASE gitlab OWNER git;"

# Connect as superuser to gitlab db and enable pg_trgm extension if not installed
psql -U pgsql -d gitlab -c "CREATE EXTENSION IF NOT EXISTS pg_trgm;"
```

* Adjust `config/database.yml`
```Yaml
production:
  adapter: postgresql
  encoding: utf8
  database: gitlab
  pool: 10
  username: git
  password: <secure password>
```

### Configuration

* Setup permissions for user `git`
```Bash
sudo chgrp -R git .
sudo chmod -R g+rwX .
sudo chmod -R o-rwx .
```

* Setup permissions for user `www`
  We are using _Apache_ to serve _GitLab_ including static pages
```Bash
sudo chmod o+rX .
sudo chmod -R o+rX public
```

* Setup `upload` directory
```Bash
sudo chown -R git public
sudo mkdir -p public/uploads/tmp
sudo chmod go= public/uploads
sudo chmod go= public/uploads/tmp
```

* Setup `/usr/home/git/repositories`
```Bash
sudo su -l git -c "mkdir -p /usr/home/git/repositories"
sudo chmod -R ug+rwX,o= /usr/home/git/repositories/
sudo chmod -R ug-s /usr/home/git/repositories/
sudo find /usr/home/git/repositories/ -type d -print0 | xargs -0 chmod g+s
```

* Adjust `config/gitlab.yml`
```Bash
 diff gitlab.yml gitlab.yml.sample 
32,34c32,34
<     host: gitlab.hvboom.org
<     port: 443 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
<     https: true # Set to true if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
---
>     host: localhost
>     port: 80 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
>     https: false # Set to true if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
70c70
<     email_from: GitLab@HVboom.org
---
>     email_from: example@example.com
72c72
<     email_reply_to: noreply@HVboom.org
---
>     email_reply_to: noreply@example.com
85c85
<     # default_theme: 5 # default: 1
---
>     # default_theme: 1 # default: 1
98,101c98,101
<       wiki: false
<       snippets: false
<       builds: false
<       container_registry: false
---
>       wiki: true
>       snippets: true
>       builds: true
>       container_registry: true
164,166c164,166
<     host: hvboom.org
<     port: 443 # Set to 443 if you serve the pages with HTTPS
<     https: true # Set to true if you serve the pages with HTTPS
---
>     host: example.com
>     port: 80 # Set to 443 if you serve the pages with HTTPS
>     https: false # Set to true if you serve the pages with HTTPS
377c377
<     enabled: true
---
>     enabled: false
398c398
<     allow_single_sign_on: ["github"]
---
>     allow_single_sign_on: ["saml"]
445,450c445,450
<       - { name: 'github',
<           app_id: 'YOUR_APP_ID',
<           app_secret: 'YOUR_APP_SECRET',
<           url: "https://github.com/",
<           verify_ssl: true,
<           args: { scope: 'user:email' } }
---
>       # - { name: 'github',
>       #     app_id: 'YOUR_APP_ID',
>       #     app_secret: 'YOUR_APP_SECRET',
>       #     url: "https://github.com/",
>       #     verify_ssl: true,
>       #     args: { scope: 'user:email' } }
619c619
<       enabled: true
---
>       # enabled: true
622c622
<       ip_whitelist: ["127.0.0.1"]
---
>       # ip_whitelist: ["127.0.0.1"]
625c625
<       maxretry: 10
---
>       # maxretry: 10
628c628
<       findtime: 60
---
>       # findtime: 60
631c631
<       bantime: 3600
---
>       # bantime: 3600
```

* Setup SMTP settings
```Bash
cd config/initializers
sudo cp smtp_settings.rb.sample smtp_settings.rb

diff smtp_settings.rb  smtp_settings.rb.sample
15,17c15,22
<     address: "localhost",
<     port: 25,
<     domain: "HVboom.org"
---
>     address: "email.server.com",
>     port: 465,
>     user_name: "smtp",
>     password: "123456",
>     domain: "gitlab.company.com",
>     authentication: :login,
>     enable_starttls_auto: true,
>     openssl_verify_mode: 'peer' # See ActionMailer documentation for other possible options
```

## Gitlab Shell

* Installed in `/usr/local/share/gitlab-shell`

* Setup `log` directory
```Bash
sudo mkdir log
sudo chgrp git log
sudo chmod g+rwX log
sudo chmod o+rX log
```

* Adjust configuration `config.yml`

```Bash
diff config.yml config.yml.sample 
16c16
< gitlab_url: "https://gitlab.hvboom.org/"
---
> gitlab_url: "http://localhost:8080"
19a20,24
> #  read_timeout: 300
> #  user: someone
> #  password: somepass
> #  ca_file: /etc/ssl/cert.pem
> #  ca_path: /etc/pki/tls/certs
21,22d25
<   ca_file: "/usr/local/etc/letsencrypt/live/hvboom.org/fullchain.pem"
<   ca_path: "/usr/local/etc/letsencrypt/live/hvboom.org"
37c40
<   bin: /usr/local/bin/redis-cli
---
>   bin: /usr/bin/redis-cli
55c58
< log_file: "/usr/local/share/gitlab-shell/log/gitlab-shell.log"
---
> log_file: "/var/log/gitlab-shell/gitlab-shell.log"
```

## Gitaly

* Installed in `/usr/local/share/gitaly`

## Use _Apache_ web server

* Setup based on official SSL recipe: https://gitlab.com/gitlab-org/gitlab-recipes/blob/master/web-server/apache/gitlab-ssl-apache24.conf


## Upgrade

* Before following the [instructions](https://gitlab.fechner.net/mfechner/Gitlab-docu/tree/master/update) mentioned in the package upgrade message ensure proper file permissions

```Bash
# login as git user

cd /usr/local/www/gitlab
sudo chown -R git:www .
chmod -R g+rX .
chmod -R o-rwx .
chmod -R g+w public log tmp

cd public/uploads
chmod -R g-rwx .
```


## Troubleshooting

### DB migration fails

If you face an issue like the following after applying a bigger package upgrade, try to reboot your system

```Bash
ActiveRecord::StatementInvalid: PG::InvalidParameterValue: ERROR:  invalid value for parameter "TimeZone": "UTC"
: SET SESSION timezone TO 'UTC'
```


### Apache configuration

❗**Attention** misleading error `Can't verify CSRF token authenticity` can occur due to a template error

```Bash
Started POST "/users/sign_in" for 80.218.160.176 at 2018-02-18 08:36:10 +0100
Processing by SessionsController#create as HTML
  Parameters: {"utf8"=>"✓", "authenticity_token"=>"[FILTERED]", "user"=>{"login"=>"root", "password"=>"[FILTERED]", "remember_me"=>"0"}}
Can't verify CSRF token authenticity
Completed 401 Unauthorized in 1606ms (ActiveRecord: 33.2ms)

ActionController::InvalidAuthenticityToken (ActionController::InvalidAuthenticityToken):
  lib/gitlab/middleware/multipart.rb:93:in `call'
  lib/gitlab/request_profiler/middleware.rb:14:in `call'
  lib/gitlab/middleware/go.rb:17:in `call'
  lib/gitlab/etag_caching/middleware.rb:11:in `call'
  lib/gitlab/middleware/read_only.rb:30:in `call'
  lib/gitlab/request_context.rb:18:in `call'
  lib/gitlab/metrics/requests_rack_middleware.rb:27:in `call'
```

**Solution**

Change the second _ProxyPassReverse_ to use http**s** instead of http

```Apache
  <Location />
    # New authorization commands for apache 2.4 and up
    # http://httpd.apache.org/docs/2.4/upgrading.html#access
    Require all granted

    #Allow forwarding to gitlab-workhorse
    ProxyPassReverse http://127.0.0.1:8080
    ProxyPassReverse https://YOUR_SERVER_FQDN/
  </Location>
```

### Gitlab Shell check failed

```Bash
...
Running /usr/local/share/gitlab-shell/bin/check
Check GitLab API access: FAILED: Failed to connect to internal API
gitlab-shell self-check failed
  Try fixing it:
  Make sure GitLab is running;
  Check the gitlab-shell configuration file:
  sudo -u git -H editor /usr/local/share/gitlab-shell/config.yml
  Please fix the error above and rerun the checks.

Checking GitLab Shell ... Finished
...
```

**Solution**

* Set the correct _GitLab_ user in `/usr/local/share/gitlab-shell/config.yml`
* Check the proxy port used in the Apache configuration and in the `unicorn.rb` configuration file are the same


### Permission denied (publickey).

If check to login via `ssh -Tv git@hvboom.org` results in a `Permission denied (publickey)` you have to ensure following settings:
* The *home* directory has 755 as permission and is owned by the user: `drwxr-xr-x  13 git            git            21 May 26 23:19 git/`
* The *.ssh* directory has 700 as permission and is owned by the user: `drwx------   2 git   git        4 May 26 23:19 .ssh/`
* The *authorized_keys* file has 600 as permission and is owned by the user: `-rw-------   1 git  git  1550 Mar 31 00:02 authorized_keys` 