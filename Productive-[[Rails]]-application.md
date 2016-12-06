## Create a dedicated user

* follow the [[Development User]] instructions
* the name of the _user_ will be the name of the application URL, like `bim.hvboom.net` for an application user _bim_


## Install the application

* login into the new user account
* Prepare the [[Ruby On Rails]] environment

    ```Bash
    # create a directory and make sure Passenger could access it
    mkdir -p RubyOnRails && chown o+rx RubyOnRails
    ```
* Checkout the [[GitLab]] repository of the application

    ```Bash
    cd RubyOnRails

    git clone git@gitlab.hvboom.net:<application repository>.git  # example: git clone git@gitlab.hvboom.net:HVboom/BuildingIntegrationModeling.git

    ln -s <application> <user>  # example: ln -s BuildingIntegrationModeling bim
    ```
* Prepare _Bundler_ production settings by creating a file _<application>/.bundler/config_

    ```Bash
---
BUNDLE_WITHOUT: "development:test"
BUNDLE_FROZEN: "1"
BUNDLE_PATH: "vendor/bundle"
BUNDLE_DISABLE_SHARED_GEMS: "true"
    ```