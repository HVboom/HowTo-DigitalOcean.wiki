## Description

> Yarn is a new node package manager that replaces the existing workflow for the npm client or other package managers while remaining compatible with the npm registry. It has the same feature set as existing workflows while operating faster, more securely, and more reliably.

> :speech_balloon: _copied from package description_

* [yarnpkg.com](https://yarnpkg.com/blog/)


## Setup Yarn package manager

* Install as normal package

    ```Bash
    sudo pkg install yarn
    ```

* Add path to binaries installed via Yarn to `$HOME/.profile`

    ```Bash
    ...
    if [ `echo "$PATH" | grep -c "$HOME/.yarn/bin"` == 0 ] 
    then
      export PATH="$PATH:$HOME/.yarn/bin" # Add Yarn to PATH for scripting
    fi
    ...
    ```

## Yarn & Angular

* Install Angular client

    ```Bash
    yarn global add @angular/cli
    ```

* Creating a new Angular app

    ```Bash
    ng new <project> --skip-install
    cd <project>
    ng set --global packageManager=yarn
    ```
