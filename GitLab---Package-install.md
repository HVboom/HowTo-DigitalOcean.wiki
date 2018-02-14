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

## Gitlab

* Installed in `/usr/local/www/gitlab`

### MySQL

* Create a MySQL user for the _GitLab_ data base using phpMyAdmin interface

    [[images/phpMyAdmin_AddGitLabUser.png]]

* Change the collation for the _GitLab_ data base to `utf8mb4_unicode_ci`

* Add _mysql2_ and _peek_mysql2_ to _Gemfile_
   ```Gemfile
   ...
   # Supported DBs
   gem 'pg', '>= 0.18.2', group: :postgres
   gem 'mysql2' #, group: :mysql
   ...

   ...
   # Perf bar
   gem 'peek', '~> 1.0.1'
   ...
   gem 'peek-mysql2' #, group: :mysql
   ...

   ```

* Install gems `sudo gem install mysql2 peek-mysql2`

* Migrate DB: `sudo su -l git -c "cd /usr/local/www/gitlab && rake db:migrate RAILS_ENV=production"`

## Gitlab Shell

* Installed in `/usr/local/share/gitlab-shell`

## Gitaly

* Installed in `/usr/local/share/gitaly`
