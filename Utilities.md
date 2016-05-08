## Check permissions

* Usage: `sudo -u <user> /usr/local/share/bin/check_permissions <file>`

  e.g. `sudo -u www /usr/local/share/bin/check_permissions /home/git/gitlab/config.ru`


* Script _/usr/local/share/bin/check_permissions_

    ```Bash
    #!/usr/bin/env bash
    
    file=$1
    # Handle non-absolute paths
    if ! [[ "$file" == /* ]] ; then
        path=.
    fi
    dirname "$file" | tr '/' $'\n' | while read part ; do
        path="$path/$part"
        # Check for execute permissions
        if ! [[ -x "$path" ]] ; then
            echo "'$path' is blocking access."
        fi
    done
    if ! [[ -r "$file" ]] ; then
        echo "'$file' is not readable."
    fi
    ```