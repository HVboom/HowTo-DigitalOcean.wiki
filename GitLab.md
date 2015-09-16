## Description

> Version Control on your Server.

> * Manage Git repositories with fine grained access controls that keep your code secure
> * Perform code reviews and enhance collaboration with merge requests
> * Each project can also have an issue tracker and a wiki
> * Used by more than 100,000 organizations, GitLab is the most popular solution to manage Git repositories on-premises
> * Completely free and open source (MIT Expat license)
> * Powered by [[Ruby on Rails]]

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



