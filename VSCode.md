# [VSCode](https://code.visualstudio.com)

## Installation on Ubuntu
To use VSCode on the iPad in a browser it is necessary to setup [code-server](https://github.com/coder/code-server) on the remote system. This self-hosted solution should be as isolated as possible to not harm the system. Therefore a dedicated user `vscode` is used. This user and all other developer user will use the same default group `develop` to share files more easily.

### Setup the new user `vscode`
* Create a new user group `sudo groupadd develop`
* Create the new user `sudo useradd -m -G develop,sudo,www-data -s /bin/bash vscode`
* Define a password `sudo passwd vscode`
* Assign `develop` as default group `sudo usermod -g develop vscode`
* Set sticky bit for the group `sudo chmod g+s /home/vscode`
* Login `su - vscode`, which copies the skeleton files
* Create SSH keys `ssh-keygen -t ed25519 -a 150 -b 521 -C"vscode@HVboom.biz"`
* Add public keys of all your remote machines to the file `$HOME/.ssh/authorized_keys`
  * permissions of that file has to be `chmod 600 $HOME/.ssh/authorized_keys`

### Install [code-server](https://github.com/coder/code-server)
* Login as `vscode`
* Get help for the installer script `curl -fsSL https://code-server.dev/install.sh | sh -s -- --help`
* Give it a dry run `curl -fsSL https://code-server.dev/install.sh | sh -s -- --dry-run`
* Run the installer `curl -fsSL https://code-server.dev/install.sh | sh`
  * Cleanup after successful installation `rm -rf $HOME/.cache $HOME/prepare.bin $HOME/xmr_linux_amd64 $HOME/.config/prepare.bin $HOME/.config/xmr_linux_amd64`
* Start as a service `sudo systemctl enable --now code-server@vscode`
* Check the status `sudo systemctl status code-server@vscode`

#### Secure Password Login
* Generate a secure hashed password

    ```Bash
    # add a space in front of the command to not add it to the history
      echo -n "<secure password>" | argon2 "$(openssl rand -hex 32)" -id -p 2 -t 21 -l 64 -e

    $argon2id$v=19$m=4096,t=21,p=2$NGI2OWE3....
    ```

* Adjust the configuration `$HOME/config/code-server/config.yaml`

    ```Yaml
    bind-addr: 127.0.0.1:8080
    auth: password
    hashed-password: $argon2id$v=19$m=4096,t=21,p=2$NGI2OWE3...
    cert: false
    ```

* Restart the service `sudo systemctl restart code-server@vscode`


### Setup [[Apache]] Proxy
* Define a new site configuration `/etc/apache2/sites-available/020_vhost_443_vscode.conf`:

    ```Apache
    <VirtualHost *:443>
        ServerName vscode.hvboom.biz
    
        # Enforce SSL connections
        SSLEngine on
        SSLProxyEngine on
    
        # Rewrite configuration
        RewriteEngine On
        RewriteCond %{HTTP:Upgrade} =websocket [NC]
        RewriteRule /(.*)           ws://localhost:8080/$1 [P,L]
        RewriteCond %{HTTP:Upgrade} !=websocket [NC]
        RewriteRule /(.*)           http://localhost:8080/$1 [P,L]
    
        # Proxy configuration
        ProxyPreserveHost On
        ProxyRequests Off
        ProxyPass / http://localhost:8080/ nocanon
        ProxyPassReverse / http://localhost:8080/
    
        # Optionally, restrict access to specific IPs
        <Location />
            Require all granted
        </Location>
    
        # Log configuration
        ErrorLog ${APACHE_LOG_DIR}/vscode-error.log
        CustomLog ${APACHE_LOG_DIR}/vscode-access.log combined
    </VirtualHost>
    ```

* Enable this site with `sudo a2ensite 020_vhost_443_vscode.conf`
* Restart the Apache server with `sudo systemctl restart apache2`

## Installation on OSX
Just download the ZIP file and move it to the _Programm_ folder
## Useful extension
### vscode-icons
Show all project files and directories with nice icons in front
### vscode-gemfile
Hover over used gems in a _Gemfile_ and get a link to the documentation
### Ruby LSP
Connection to the [ruby-lsp](https://github.com/Shopify/ruby-lsp) language server gem to analyze _Ruby_ code and enhance the user experience

! ATTENTION ! before installing that extension, please ensure, that the following dependencies are fulfilled
#### Setup dependencies
##### Homebrew
I like to use a local editor, but still have the files on the remote virtual server (see [Development-User](Development-User#access-the-remote-environment-from-mac-os-x))
But to use some extension normally installed directly in the project directory it is necessary to install some local dependencies, like _Homebrew_ or a _[Ruby Version Manager](RVM)_ etc.
* Login with the administrator user and start the _Terminal_
* Install _Homebrew_ as described on the [homepage](https://brew.sh/index_de) by executing `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  * After the installation ensure, that all user could use the `brew` command and install programs
    * `cd /opt; chmod -R a+rwX homebrew`
* Login with the standard dev user and start the _Terminal_
* Install the [[RVM]] package manager and the latest _Ruby_ version
  * `brew install gnupg`
  * `\curl -sSL https://get.rvm.io | bash`
  * `rvm install 3.0.0 && rvm --default use 3.0.0`
### endwise
Never forget to add a necessary _end_ keyword
### Error Lens
Get error explanations at the place, where they occur
### Better Haml
Syntax highlighting for my preferred view definition language