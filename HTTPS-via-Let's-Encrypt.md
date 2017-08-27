# Setup [Let's Encrypt](https://letsencrypt.org/getting-started/)

* Install the [Certbot](https://certbot.eff.org/#freebsd-apache) client by running `sudo certbot certonly`
  * installed files are stored in `/usr/local/etc/letsencrypt`
  * log file can be found in `/var/log/letsencrypt/letsencrypt.log`

* Setup Rails application to serve HTTPS only (hints from [SSL with Rails 5](http://blog.bigbinary.com/2016/08/24/rails-5-adds-more-control-to-fine-tuning-ssl-usage.html))
  * add followings lines to `config/environments/development.rb` and `config/environments/production.rb`
    ```Ruby
      # Force all access to the app over SSL, use Strict-Transport-Security, and use secure cookies.
     config.force_ssl = true
     config.ssl_options = { hsts: { preload: true } }
    ```