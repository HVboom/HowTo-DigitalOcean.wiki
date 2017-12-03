# Setup [Let's Encrypt](https://letsencrypt.org/getting-started/)

* Install the [Certbot](https://certbot.eff.org/#freebsd-apache) client by running `sudo certbot certonly`
  * installed files are stored in `/usr/local/etc/letsencrypt`
  * log file can be found in `/var/log/letsencrypt/letsencrypt.log`

* Setup Rails application to serve HTTPS only (hints from [SSL with Rails 5](http://blog.bigbinary.com/2016/08/24/rails-5-adds-more-control-to-fine-tuning-ssl-usage.html))
  ## :exclamation: ATTENTION: currently a _to many redirects_ error occur with the following settings :exclamation:
  * add followings lines to `config/environments/development.rb` and `config/environments/production.rb`
    ```Ruby
      # Force all access to the app over SSL, use Strict-Transport-Security, and use secure cookies.
     config.force_ssl = true
     config.ssl_options = { hsts: { preload: true } }
    ```

## Renew certificates

* always run a _dry-run_ first: `sudo certbot renew --dry-run`
* because some sites are only reachable via HTTPS it is necessary to relax that setting for the update
  * change following Apache configuration files and restart the server `sudo service apache24 restart`
    ```Bash
    cd /usr/local/etc/apache24/Includes
    sudo mv 040_vhost_443_rails_development.conf 040_vhost_443_rails_development.conf_
    sudo vi 045_vhost_080_rails_development.conf
    ```

    ```ApacheConf
    ...
    UseCanonicalName Off

    ServerAlias *.ror.HVboom.org
    # remove comment of next line before you renew your Let's Encrypt certificates
    ServerAlias *.ror.ssl.HVboom.org
    VirtualDocumentRoot "/home/%1/RubyOnRails/%2/public"
    ...
    ```
* Update the certificates and adjust the file permissions
    ```Bash
    sudo certbot renew
    cd /usr/local/etc/letsencrypt/
    sudo chmod -R go+rX .
    ```
* Reinforce the HTTPS settings by reverting the above changes and do not forget to restart the Apache server afterwards