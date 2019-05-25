# Setup [Let's Encrypt](https://letsencrypt.org/getting-started/)

* Install the [Certbot](https://certbot.eff.org/#freebsd-apache) client by running `sudo certbot certonly`
  * installed files are stored in `/usr/local/etc/letsencrypt`
  * log file can be found in `/var/log/letsencrypt/letsencrypt.log`

* Obtain all certificates
  ```Bash
  sudo certbot certonly --webroot \
    -w /home/jekyll/Live/Homepage -d hvboom.org -d www.hvboom.org \
    -w /usr/local/www/gitlab-ce/public -d gitlab.hvboom.org \
    -w /usr/local/www/apache24/data/admin/phpMyAdmin -d phpmyadmin.hvboom.org \
    -w /home/hvdigitalsafe/RubyOnRails/hvdigitalsafe/public -d hvdigitalsafe.hvboom.org \
    -w /home/hvkeyguard/RubyOnRails/hvkeyguard/public -d hvkeyguard.hvboom.org \
    -w /home/mario/RubyOnRails/HVDigitalSafe/public -d hvdigitalsafe.demo.hvboom.org \
    -w /home/mario/RubyOnRails/HVKeyGuard/public -d hvkeyguard.demo.hvboom.org \
    -w /home/mario/RubyOnRails/HVWorkout/public -d hvworkout.api.demo.hvboom.org \
    -w /home/mario/RubyOnRails/HVWorkout/public/frontend -d hvworkout.demo.hvboom.org \
    -w /home/jekyll/Projects -d jekyll.hvboom.org \
    -w /home/jekyll/Preview -d preview.hvboom.org \
    -w /home/jekyll/Live -d docs.hvboom.org
  ```

* Setup Rails application to serve HTTPS only (hints from [SSL with Rails 5](http://blog.bigbinary.com/2016/08/24/rails-5-adds-more-control-to-fine-tuning-ssl-usage.html))
  ## :exclamation: ATTENTION: currently a _to many redirects_ error occur with the following settings :exclamation:
  * add followings lines to `config/environments/development.rb` and `config/environments/production.rb`
    ```Ruby
      # Force all access to the app over SSL, use Strict-Transport-Security, and use secure cookies.
     config.force_ssl = true
     config.ssl_options = { hsts: { preload: true } }
    ```

## Renew certificates

* Because some sites are only reachable via HTTPS it is necessary to relax that setting for the update
  * Change following Apache configuration files and restart the server `sudo service apache24 restart`
    ```Bash
    cd /usr/local/etc/apache24/Includes
    sudo mv 000_vhost_080_default.conf 000_vhost_080_default.conf_
    sudo mv 000_vhost_080_certbot.conf_ 000_vhost_080_certbot.conf
    ```
* Always run a _dry-run_ first: `sudo certbot renew --dry-run`
* Update the certificates and adjust the file permissions
    ```Bash
    sudo certbot renew
    cd /usr/local/etc/letsencrypt/
    sudo chmod -R go+rX .
    ```
* Reinforce the HTTPS settings by reverting the above changes and do not forget to restart the Apache server afterwards
    ```Bash
    cd /usr/local/etc/apache24/Includes
    sudo mv 000_vhost_080_default.conf_ 000_vhost_080_default.conf
    sudo mv 000_vhost_080_certbot.conf 000_vhost_080_certbot.conf_
    sudo service apache24 restart
    ```