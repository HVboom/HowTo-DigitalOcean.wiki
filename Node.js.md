## Description

> node - evented I/O for V8 javascript

> :speech_balloon: _copied from package description_

* [NodeJS.org](http://nodejs.org/)


## Setup Node.js

* Install as normal package

    ```Bash
    sudo pkg install node
    ```

## Downgrade to version 8 for [[Meteor]]

* Currently (29.01.2019) only version 8 is working with Meteor bundles

    ```Bash
    sudo pkg install node8
    sudo pkg install npm-node8
    # install patch
    sudo npm install --global npm

    # node-gyp necessary to compile "fibers"
    sudo npm install --global node-gyp

    # correct access rights
    cd /usr/local/lib/node_modules
    sudo chmod -R o+rX  .
    cd /usr/local/bin
    sudo chmod -h o+rx node-gyp npm npx
    ```
