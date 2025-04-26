## Create a new user account on Ubuntu

> Man page [_useradd(8)_](https://manpages.ubuntu.com/manpages/noble/en/man8/useradd.8.html)

```Bash
# -G = <list of secondary groups> (optional): group _sudo_ allows _sudo_ commands
# -m = create a home directory
# -s = <login shell>: must be defined in _/etc/shells_
sudo useradd -G develop,www-data,rvm -m -s /bin/bash <user name>
sudo passwd <user name>
```

### Add a user permanently to a user group

```Bash
sudo usermod -a -G <group name> <user name>
```

## Create a new user account on FreeBSD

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

See [ssh-keygen](https://www.ssh.com/academy/ssh/keygen) for further details.

```Bash
# login with `su - <user name>`
#   -t ed25519 = newest standard encryption algorithm
#   -a 150     = how many times the generated key is mangled around - good values are between 80 and 200 turnaround
#   -b 521     = number of bits for the key - allowed values are 256, 384 or 521 bits
#   -C         = comment for easier key recognition 
# the usage of a passphrase is recommended
ssh-keygen -t ed25519 -a 150 -b 521 -C"<user name>@HVboom.biz"
```

* Add public keys of all your remote machines to the file _$HOME/.ssh/authorized_keys_
  * permissions of that file has to be `600`


## Setup [Rails](Ruby-on-Rails) development environment

### Install [RVM](RVM#setup-script-to-install-rvm-into-a-users-home-directory)

> [!NOTE]
> Not needed on Ubuntu due to centralised [RVM](RVM#setup-rvm-on-ubuntu) setup

See [RVM Security](https://rvm.io/rvm/security) for further details.

```Bash
# Download the gpg keys
gpg2 --keyserver keyserver.ubuntu.com --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB

/usr/local/share/bin/setup_rvm
```

### Add user to [GitHub](https://github.com/settings/keys)

* Login to your GitHub account
* Add the public SSH key `cat .ssh/id_ed25519.pub`
* Ensure, that your GitHub key is added to the SSH agent `ssh-add .ssh/id_ed25519`
* Test the connection with `ssh -T git@github.com`
  * This message should be printed: `Hi <GitHub user>! You've successfully authenticated, but GitHub does not provide shell access.`
  * If not please see [GitHub Troubleshooting SSH](https://docs.github.com/en/authentication/troubleshooting-ssh/error-permission-denied-publickey)

### Configure [[Git]] (see [GitPro](http://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup))

```Bash
git config --global user.name "<full user name>"
git config --global user.email "<user email>"
git config --global push.followTags true
```

### Create development directory for Ubuntu

```Bash
# create a directory and make sure Passenger could access it
mkdir -p $HOME/RubyOnRails && chmod o+rx $HOME && chgrp www-data $HOME/RubyOnRails && chmod g+s $HOME/RubyOnRails
```

### Create development directory for FreeBSD

```Bash
# create a directory and make sure Passenger could access it
mkdir -p $HOME/RubyOnRails && chmod o+rx $HOME && chgrp www $HOME/RubyOnRails
```


## Access the remote environment from Mac OS X

### Install [Fuse for macOS](https://osxfuse.github.io)

* Download and install the latest package - I installed 4.0.1

### Install [SSHFS](https://github.com/libfuse/sshfs/releases)

* Download and install the latest package - I installed 2.5.0 using the link provided on [Fuse for macOS](https://osxfuse.github.io)
  * Current release of SSHFS is 3.7.1, but I don't want to compile it on my own for the time being
* To use such an "_old_" version a symbolic link with the correct access rights has to be created
  ```Bash
  cd /usr/local/lib
  sudo ln -s libosxfuse.2.dylib libosxfuse_i64.2.dylib 
  sudo chmod -h 755 libosxfuse_i64.2.dylib
  ```

### Create a volume

* Create a shell script based on following template. Just substitute `<Remote Home>`, `<Remote User>` and `<Local User>`, `<Local Directory>` accordingly.
  * Details regarding the SSHFS options can be found in the [OSX Fuse Wiki](https://github.com/osxfuse/osxfuse/wiki/Mount-options)

  ```Bash
  #!/usr/bin/env bash
  
  # sshfs -o reconnect,auto_cache,auto_xattr,noappledouble,noapplexattr,volname=RubyOnRails <Remote User>@hvboom.org:RubyOnRails /Users/<Local User>/<Local Directory>/RubyOnRails
  sshfs -o reconnect,auto_cache,auto_xattr,noappledouble,noapplexattr,volname=RubyOnRails mario@hvboom.org:RubyOnRails /Users/hvboom/HVboomRemote/RubyOnRails
  ```