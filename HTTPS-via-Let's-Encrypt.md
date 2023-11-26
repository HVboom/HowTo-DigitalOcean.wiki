# Setup [Let's Encrypt](https://letsencrypt.org/getting-started/)

* Install the [Certbot](https://certbot.eff.org/#freebsd-apache) client by running `sudo certbot certonly`
  * installed files are stored in `/usr/local/etc/letsencrypt`
  * log file can be found in `/var/log/letsencrypt/letsencrypt.log`

* Obtain all certificates
  ```Bash
  sudo certbot certonly --dry-run --webroot \
    -w /home/jekyll/Live/Homepage -d hvboom.org -d www.hvboom.org \
    -w /home/hvdigitalsafe/RubyOnRails/HVDigitalSafe/public -d hvdigitalsafe.hvboom.org \
    -w /home/hvkeyguard/RubyOnRails/HVKeyGuard/public -d hvkeyguard.hvboom.org \
    -w /home/demo/RubyOnRails/HVDigitalSafe/public -d hvdigitalsafe.demo.hvboom.org \
    -w /home/demo/RubyOnRails/HVKeyGuard/public -d hvkeyguard.demo.hvboom.org \
    -w /home/mario/RubyOnRails/HVDigitalSafe/public -d hvdigitalsafe.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVKeyGuard/public -d hvkeyguard.mario.hvboom.org \
    -w /home/demo/RubyOnRails/HVPlayground/public -d hvplayground.demo.hvboom.org \
    -w /home/mario/RubyOnRails/HVPlayground/public -d hvplayground.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVLookBook/public -d hvlookbook.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVControlTower/public -d hvcontroltower.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVMembership/public -d hvmembership.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVEntitlement/public -d hventitlement.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVLogger/public -d hvlogger.mario.hvboom.org \
    -w /home/mario/RubyOnRails/HVTurtleGraphics/public -d hvturtlegraphics.mario.hvboom.org \
    -w /home/jekyll/Projects -d jekyll.hvboom.org \
    -w /home/jekyll/Preview -d preview.hvboom.org \
    -w /home/jekyll/Live -d docs.hvboom.org
    
  
  
  # Demo
    -w /home/demo/RubyOnRails/HVLookBook/public -d hvlookbook.demo.hvboom.org \
    -w /home/demo/RubyOnRails/HVControlTower/public -d hvcontroltower.demo.hvboom.org \
    -w /home/demo/RubyOnRails/HVMembership/public -d hvmembership.demo.hvboom.org \
    -w /home/demo/RubyOnRails/HVEntitlement/public -d hventitlement.demo.hvboom.org \
    -w /home/demo/RubyOnRails/HVLogger/public -d hvlogger.demo.hvboom.org \
  
    -w /home/demo/RubyOnRails/HVTurtleGraphics/public -d hvturtlegraphics.demo.hvboom.org \
  
  
  # Production
    -w /home/hvlookbook/RubyOnRails/HVLookBook/public -d hvlookbook.hvboom.org \
    -w /home/hvcontroltower/RubyOnRails/HVControlTower/public -d hvcontroltower.hvboom.org \
    -w /home/hvmembership/RubyOnRails/HVMembership/public -d hvmembership.hvboom.org \
    -w /home/hventitlement/RubyOnRails/HVEntitlement/public -d hventitlement.hvboom.org \
    -w /home/hvlogger/RubyOnRails/HVLogger/public -d hvlogger.hvboom.org \
  
    -w /home/hvturtlegraphics/RubyOnRails/HVTurtleGraphics/public -d hvturtlegraphics.hvboom.org \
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
  * Change following Apache configuration files and restart the server
    ```Bash
    cd /usr/local/etc/apache24/Includes
    sudo mv 000_vhost_080_default.conf 000_vhost_080_default.conf_
    sudo mv 000_vhost_080_certbot.conf_ 000_vhost_080_certbot.conf
    sudo service apache24 restart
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