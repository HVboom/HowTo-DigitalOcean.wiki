## Get an account on [Digital Ocean](https://digitalocean.com) to setup a new droplet.

I choose:

* Standard pricing plan for 25$ a month - 4 GB Memory / 2 AMD vCPUs / 80 GB Disk / FRA1
* Ubuntu 24.04 (LTS) x64
* FQDN: HVboom.biz (living on 64.226.121.115 - IPv6: 2a03:b0c0:3:d0::19fc:d001)
* Create the necessary SSH keys for a new administrator _biz_ and paste the public key to DigitalOcean

  ```bash
  # New admin user:
  adduser biz
  usermod -aG sudo biz

  # Allow `sudo` commands without password
  sudo EDITOR=vim visudo
  # add following line below this one: "%sudo   ALL=(ALL:ALL) ALL"
  biz ALL=(ALL) NOPASSWD:ALL


  # Options:
  #   -t ed25519 = newest standard encryption algorithm
  #   -a 150     = how many times the generated key is mangled around - good values are between 80 and 200 turnaround
  #   -b 521     = number of bits for the key - allowed values are 256, 384 or 521 bits
  # the usage of a passphrase is recommended
  ssh-keygen -t ed25519 -a 150 -b 521 -C"biz@HVboom.biz"

  Generating public/private ed25519 key pair.
  Enter file in which to save the key (/home/biz/.ssh/id_ed25519): .ssh/id_ed25519
  Enter passphrase (empty for no passphrase): <secret password>
  Enter same passphrase again: <secret password>
  Your identification has been saved in /home/freebsd/.ssh/id_ed25519.
  Your public key has been saved in /home/biz/.ssh/id_ed25519.pub.
  The key fingerprint is:
  256 SHA256:V+ER0uCD6u/BW9BjkrdIC4gkYKRzKLazZbsBHFIcv7U biz@HVboom.biz (ED25519)
  +--[ED25519 256]--+
  |o+o.      oo+.   |
  |+o..     o o.o   |
  |Boo . . . o o    |
  |==o. + o o o     |
  | =.oo E S *      |
  |  * .. + O o     |
  | . o  . = o      |
  |    o  . +       |
  |   .   .+        |
  +----[SHA256]-----+
  
  # ssh-keygen -lvf /home/biz/.ssh/id_ed25519_biz.pub
  cat $HOME/.ssh/id_ed25519.pub
  ```

## Doing the basic setup to secure the VPS and install the basics:

### Setup DNS

* Setup DNS to reach the droplet by name see [DNS Setup](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean)

    | Record type | Name | IP address                | Comment                |
    |:-----------:|:----:|:--------------------------|:-----------------------|
    | A           | @    | 64.226.121.115            |                        |
    | AAAA        | @    | 2a03:b0c0:3:d0::19fc:d001 |                        |
    | CNAME       | www  | hvboom.biz.               | enable virtual hosts   |
    | TXT         | @    | v=spf1 a -all             | legitimate mail server |


### Basic setup

* Follow the instructions for the [Initial Server Setup](https://www.digitalocean.com/community/tutorials/how-to-get-started-with-freebsd-10-1)
    * Login `ssh freebsd@HVboom.org`
    * Follow the instruction to change the default shell to _Bash_

* Update everything to the latest versions: 

    * Do not install source code (_/usr/src/_) for core system, because I do no plan to compile it on my own.
      Change the configuration file _/etc/freebsd-update.conf_:

        ```Bash
        sudo vi /etc/freebsd-update.conf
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
    alias r='fc -s'
    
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


#### Setup SSH 

* Hardening the [Security](https://www.sshaudit.com/hardening_guides.html#ubuntu_24_04_lts)

    ```Bash
    # Login as root user
    cd /etc/ssh
    
    # Re-generate the ED25519 and RSA keys
    rm /etc/ssh/ssh_host_*
    ssh-keygen -t ed25519 -f ./ssh_host_ed25519_key -N "" -C "HVboom.biz"
    ssh-keygen -t rsa -b 4096 -f ./ssh_host_rsa_key -N "" -C "HVboom.biz"
    
    # Remove small Diffie-Hellman moduli
    cp -p moduli moduli.ORIGIN
    awk '$5 >= 3071' moduli > moduli.safe
    mv moduli.safe moduli
    
    # Create a file sshd_config.d/ssh-audit_hardening.conf with following content
    vi sshd_config.d/ssh-audit_hardening.conf
    
    ===> Start content
    # Enforce SSH keys
    HostKey /etc/ssh/ssh_host_ed25519_key
    HostKey /etc/ssh/ssh_host_rsa_key
    
    # Restrict Root Access
    PermitRootLogin prohibit-password
    PasswordAuthentication no
    
    # Restrict key exchange, cipher, and MAC algorithms, as per sshaudit.com
    # hardening guide.
    KexAlgorithms sntrup761x25519-sha512@openssh.com,gss-curve25519-sha256-,curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group18-sha512,diffie-hellman-group-exchange-sha256,gss-group16-sha512-,diffie-hellman-group16-sha512
    
    Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-gcm@openssh.com,aes128-ctr
    
    MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com
    
    HostKeyAlgorithms sk-ssh-ed25519-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,sk-ssh-ed25519@openssh.com,ssh-ed25519,rsa-sha2-512,rsa-sha2-256
    
    CASignatureAlgorithms sk-ssh-ed25519@openssh.com,ssh-ed25519,rsa-sha2-512,rsa-sha2-256
    
    GSSAPIKexAlgorithms gss-curve25519-sha256-,gss-group16-sha512-
    
    HostbasedAcceptedAlgorithms sk-ssh-ed25519-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,sk-ssh-ed25519@openssh.com,ssh-ed25519,rsa-sha2-512,rsa-sha2-256
    
    PubkeyAcceptedAlgorithms sk-ssh-ed25519-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,sk-ssh-ed25519@openssh.com,ssh-ed25519,rsa-sha2-512,rsa-sha2-256
    <=== End content
    
    
    # Restart the SSH service
    sudo service ssh restart
    ```

  * check the setting via [SSH Audit](https://www.sshaudit.com)

##### SSH agent

* Running the SSH agent automatically by creating _/usr/local/share/bash/.ssh_agent_:

    ```Bash
    #!/usr/local/bin/bash
    
    SSH_DIR="${HOME}/.ssh"
    SSH_ENV="${SSH_DIR}/environment"
    SSH_ED25519_ID="${SSH_DIR}/id_ed25519"
    SSH_RSA_ID="${SSH_DIR}/id_rsa"
    
    function start_agent {
      if [ -e "${SSH_ED25519_ID}" ] || [ -e "${SSH_ID}" ]; then
        echo "Initialising new SSH agent..."
        mkdir -p "${SSH_DIR}" && chmod 750 "${SSH_DIR}"
        /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
        chmod 600 "${SSH_ENV}"
        . "${SSH_ENV}" > /dev/null
        /usr/bin/ssh-add
        ps -efp ${SSH_AGENT_PID} > /dev/null && echo "succeeded"
      fi
    }
    
    # Source SSH settings, if applicable
    if [ -f "${SSH_ENV}" ]; then
      . "${SSH_ENV}" > /dev/null
      ps -efp ${SSH_AGENT_PID} > /dev/null || {
        start_agent;
      }
    else
      start_agent;
    fi
    ```

* run that file automatically on login by adding following code to the global _/usr/local/share/bash/profile_:

    ```Bash
    # Start the SSH agent for GitHub
    if [ -r "$globalSettings/.ssh_agent" ]; then
      . "$globalSettings/.ssh_agent"
    fi
    ```

### Setup [Firewall](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)

* Define firewall rules:

    ```Bash
    # Install the firewall
    sudo apt-get update
    sudo apt-get install ufw  

    # Default rules
    sudo ufw default deny incoming
    sudo ufw default allow outgoing

    # Allow SSH connections
    sudo ufw allow OpenSSH
    sudo ufw enable
    sudo ufw status verbose
    ```

### Setup Timezone

* Select appropriate timezone for the server located in _Frankfurt_:
    * `timedatectl`
    * `timedatectl list-timezones | grep -I europe`
    * `sudo timedatectl set-timezone Europe/Zurich`
 ```

# Hint usage of the Digital Ocean console
* ensure, that you have a password set for the _biz_ and _root_ user to be able to login through the console
* configure your keyboard layout to US, because that is strictly enforced by the console