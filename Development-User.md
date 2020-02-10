## Create a new user account

> Man page [_pw(8)_](https://www.freebsd.org/cgi/man.cgi?query=pw&sektion=8)

```Bash
# -n = <user name>
# -g = <primary group> (optional) - default: creating a new group with the same name as the user
# -G = <list of secondary groups> (optional): group _wheel_ allows _sudo_ commands
# -m = create a home directory
# -d = <home directory> (optional) - default: /home/<user name>
# -c = <comment> (optional)
# -s = <login shell>: must be defined in _/etc/shells_
# -k = <directory of skeleton dot files>: use _/var/empty_ to not create any dot files
# -h - = <disable password based login>
# -w yes = <password is the same as the user name>
# -p 0m = expire password on first login
sudo pw useradd -n "<user name>" -G staff,www -m -k /var/empty -c "Rails developer" -s /usr/local/bin/bash -w yes -p +0m
```

## Setup SSH access

### Generate SSH key for the new user

```Bash
# login as user <user name> or use `su - <user name>`
ssh-keygen -t rsa -C "<user email>"
```

* Add public keys of all your remote machines to the file _$HOME/.ssh/authorized_keys_
  * permissions of that file has to be `600`


## Setup [Rails](Ruby-on-Rails) development environment

### Install [RVM](RVM#setup-script-to-install-rvm-into-a-users-home-directory)

```Bash
/usr/local/share/bin/setup_rvm
```

### Add user to [[GitLab]]

* Login as an administration user
* Create a new user account: [GitLab](http://gitlab.hvboom.org/admin/users/new)
* Add the public SSH key to that user

### Configure [[Git]] (see [GitPro](http://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup))

```Bash
git config --global user.name "<full user name>"
git config --global user.email "<user email>"
git config --global push.followTags true
```

### Create development directory

```Bash
# create a directory and make sure Passenger could access it
mkdir -p $HOME/RubyOnRails && chmod o+rx $HOME && chgrp www $HOME/RubyOnRails
```