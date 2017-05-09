# Receipt - use UUIDs

* Tip found on [blog.bigbinary.com](http://blog.bigbinary.com/2016/04/04/rails-5-provides-application-config-to-use-UUID-as-primary-key.html)
* Add following lines to your `config/application.rb`

    ```YAML
    # Use UUIDs instead of integer as primary keys
    config.generators do |g| 
      g.orm :active_record, primary_key_type: :uuid
    end 
    ```