## Description

> THE FASTEST WAY TO BUILD JAVASCRIPT APPS
>
> Meteor is an open source platform for web, mobile, and desktop.

> :speech_balloon: _copied from home page_

* [Meteor.com](https://www.meteor.com/)


## Setup Meteor on FreeBSD

1. Install all dependency packages
  * [[Node.js]]
  * [[Python]]
  * [[GCC]]
  * [[MongoDB]]
  * [[Phusion Passenger]]
    * Details can be found [here](https://www.phusionpassenger.com/library/walkthroughs/deploy/meteor/ownserver/apache/oss/tarball/deploy_app.html)

2. Install Meteor

    Because FreeBSD is not official supported by Meteor you have to adjust some platform specific settings. I found a starting point on [unibia.com](http://www.unibia.com/unibianet/freebsd/install-meteor-freebsd) for these adjustments, but had to change them to be compatible with the current Meteor version.

    ```Bash
    fetch https://raw.githubusercontent.com/tuaris/meteor-freebsd/master/install.sh 
    ```