# [VSCode](https://code.visualstudio.com)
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