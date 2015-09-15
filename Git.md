## Description

> Git is a free and open source distributed version control system designed to
handle everything from small to very large projects with speed and efficiency.

> :speech_balloon: _copied from package description_

* [Git-scm.com](http://git-scm.com/)
* [GitHub](https://github.com/git/git) 


## Setup Git

* Install the Git package:

    ```Bash
    sudo pkg install git

    ...

    >  ===> Creating users and/or groups.
    >  Creating group 'git_daemon' with gid '964'.
    >  Creating user 'git_daemon' with uid '964'.
    >  [12/12] Extracting git-2.4.6: 100%
    >  Updating /etc/shells
    >  Message for git-2.4.6:
    >  ------------------------------------------------------------------------
    >  *************************** GITWEB *************************************
    >  If you installed the GITWEB option please follow these instructions:
    >  
    >  In the directory /usr/local/share/examples/git/gitweb you can find all files to
    >  make gitweb work as a public repository on the web.
    >  
    >  All you have to do to make gitweb work is:
    >  1) Copy the files /usr/local/share/examples/git/gitweb/* to a directory on
    >     your web server (e.g. Apache2) in which you are able to execute
    >     CGI-scripts.
    >  2) In gitweb.cgi, adjust the variable $projectroot to point to
    >     your git repository (that is where you have your *.git project
    >     directories).
    >  *************************** GITWEB *************************************
    >  
    >  *************************** CONTRIB ************************************
    >  If you installed the CONTRIB option please note that the scripts are
    >  installed in /usr/local/share/git-core/contrib. Some of them require
    >  other ports to be installed (perl, python, etc), which you may need to
    >  install manually. 
    >  *************************** CONTRIB ************************************
    >  ------------------------------------------------------------------------

    ```

    * Currently GitWeb is not installed

* Use a dedicate user to host your own repositories:

    ```Bash
    # -n = <user name>
    # -g = <primary group> (optional) - default: creating a new group with the same name as the user
    # -G = <list of secondary groups> (optional)
    # -m = create a home directory
    # -d = <home directory> (optional) - default: /home/<user name>
    # -c = <comment> (optional)
    # -s = <login shell>: must be defined in _/etc/shells_
    # -k = <directory of skeleton dot files>: use _/dev/null_ to not create any dot files
    # -h - = <disable password based login>
    sudo pw useradd -n git -m -k /dev/null -c GitLab -s /usr/local/libexec/git-core/git-shell -h -
    ```

* Create a Bash script to easily execute commands as the _git_ user (e.g. _/home/freebsd/bin/guc_):

    ```Bash
    #!/usr/bin/env bash
    
    # run a command as the git user starting in the home directory 
    
    command="$@"
    prefix="sudo -u git -H bash -c '"
    env="[[ -r \"\$HOME/.profile\" ]] && source \"\$HOME/.profile\" && "
    dir="cd \$HOME && "
    suffix="'"
    script="${prefix}"
    script+="${env}"
    script+="${dir}"
    script+="${command}"
    script+="${suffix}"
    
    echo "run command: $script"
    eval "$script"
    ```

* All repositories can be maintained with [[GitLab]]