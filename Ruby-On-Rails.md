## Create a new application using *edge* [Rails](http://rubyonrails.org)

* Use script _create_edge_rails_project_ stored at _/usr/local/share/bin_:

    ```Bash
    #!/usr/bin/env bash
    
    # TODO: check parameter & display usage section
    project=$1
    ruby_version='ruby-'${2:-2.3.1}
    
    project_path=$HOME/RubyOnRails/$project
    gemfile=$project_path/Gemfile
    
    # TODO: check RVM environment - rvm list known - ...
    # source necessary RVM scripts into current shell environment
    source $HOME/.rvm/scripts/rvm
    type rvm | head -n 1 | grep -q "rvm is a function"
    success=$?
    if ! [[ $success ]]
    then
      echo "RVM is not installed - $success"
      exit $success
    fi
    
    # Save an existing project
    # TODO: create save directory path using a timestamp
    if [[ -e $project_path ]]
    then
      saved_project_path=$project_path'.SAVED'
      echo "Project already exists - saved as $saved_project_path."
      mv $project_path $saved_project_path
    fi
    
    # Create Gemfile for edge rails
    mkdir $project_path
    cat <<EOF >$gemfile
    #ruby=$ruby_version
    #ruby-gemset=$project
    #
    source 'https://rubygems.org'
    
    gem 'rails', github: 'rails/rails'
    EOF
    
    # Install rails from GitHub repository - RVM environment automatically starts the bundler
    cd $project_path
    
    # Create rails project
    # --dev   : using the edge version
    # --force : update the Gemfile
    # --skip-bundle : the Gemfile has to be fixed first
    #    the changed Gemfile does not contain the Gemset definition anymore
    #    the path to the Rails gem is wrong
    bundle exec rails new . --dev --force --skip-bundle
    
    # Fix Gemfile
    tmp_gemfile=/tmp/Gemfile_$project
    
    cat <<EOF >$tmp_gemfile
    #ruby=$ruby_version
    #ruby-gemset=$project
    #
    source 'https://rubygems.org'
    
    EOF
    
    tail -n+3 Gemfile | head -n1 | sed 's/gems\"$/bundler\/gems\"/' >> $tmp_gemfile
    tail -n+4 Gemfile >> $tmp_gemfile
    mv $tmp_gemfile $gemfile
    
    # Install all gems
    bundle install
    
    # Ensure to restart the application
    touch $project_path/tmp/restart.txt
    ```

* Rails App Composer - manual setup

  * Preferences
    ```Ruby
    # Setup
    prefs[:dev_webserver] = 'passenger'
    prefs[:prod_webserver] = 'passenger'
    prefs[:database] = 'mysql'
    prefs[:templates] = 'haml'
    prefs[:tests] = 'spec'
    prefs[:continuous_testing] = 'guard'
    prefs[:frontend] = 'bootstrap3'
    prefs[:email] = 'smtp'
    prefs[:authentication] = 'device'
    prefs[:devise_modules] = 'inevitable'
    prefs[:authorization] = 'pundit'
    prefs[:dashboard] = 'none'
    prefs[:form_builder] = 'simple_form'
    
    # Admin
    prefs[:admin] = 'rails_admin'

    # Analytics
    prefs[:analytics] = 'none'

    # Gems
    
    # Init
    
    # Analytics
    prefs[:analytics] = 'none'

    # Core

    # Deployment
    prefs[:deployment] = 'capistrano3'
    ```

  * Gemfile

    ```Ruby
    # Admin
    gem 'rails_admin'

    # Gems
    gem 'mysql2'

    gem 'haml-rails'
    gem 'html2haml', :group => :development

    gem 'rails_apps_testing', :group => :development
    gem 'rspec-rails', :group => [:development, :test]
    gem 'spring-commands-rspec', :group => :development
    gem 'factory_girl_rails', :group => [:development, :test]
    gem 'faker', :group => [:development, :test]
    gem 'capybara', :group => :test
    gem 'database_cleaner', :group => :test
    gem 'launchy', :group => :test
    gem 'selenium-webdriver', :group => :test

    gem 'guard-bundler', :group => :development
    gem 'guard-rails', :group => :development
    gem 'guard-rspec', :group => :development
    gem 'rb-inotify', :group => :development, :require => false
    gem 'rb-fsevent', :group => :development, :require => false
    gem 'rb-fchange', :group => :development, :require => false

    gem 'rails_layout', :group => :development
    gem 'bootstrap-sass'

    gem 'devise'
    gem 'devise_invitable'

    gem 'pundit'

    gem 'simple_form'

    gem 'figaro'

    # Deployment
    gem 'capistrano', group: :development
    gem 'capistrano-rvm', group: :development
    gem 'capistrano-bundler', group: :development
    gem 'capistrano-rails', group: :development
    gem 'capistrano-rails-console', group: :development

    ```

  * Scripts

    * Stage 2
      ```Bash
      # Admin
      generate 'rails_admin:install'

      # Gems
      copy_from_repo 'config/database-mysql.yml'
      gsub_file "config/database.yml", /username: .*/, "username: #{app_name}"
      gsub_file "config/database.yml", /password:/, "password: #{mysql_password}"
      gsub_file "config/database.yml", /database: myapp_development/, "database: #{app_name}_development"
      gsub_file "config/database.yml", /database: myapp_test/,        "database: #{app_name}_test"
      gsub_file "config/database.yml", /database: myapp_production/,  "database: #{app_name}_production"
      run 'bundle exec rake db:create:all'

      generate 'simple_form:install --bootstrap'

      run 'figaro install'

      # Deployment
      run 'bundle exec cap install'

      # Device
      gsub_file 'config/initializers/filter_parameter_logging.rb', /:password/, ':password, :password_confirmation'
      generate 'devise:install'
      generate 'devise_invitable:install'
      generate 'devise user'

      gsub_file 'app/models/user.rb', /:registerable,/, ":registerable, :confirmable,"
      generate 'migration AddConfirmableToUsers confirmation_token:string confirmed_at:datetime confirmation_sent_at:datetime unconfirmed_email:string'
      run 'bundle exec rake db:migrate'
      ```

    * Stage 3
      ```Bash
      inject_into_file 'config/secrets.yml', "\n" + "  domain_name: example.com", :after => "development:"
      inject_into_file 'config/secrets.yml', "\n" + "  domain_name: <%= ENV[\"DOMAIN_NAME\"] %>", :after => "production:"

      inject_into_file 'config/secrets.yml', "\n" + '  domain_name: example.com' + " ", :after => "test:"
      inject_into_file 'config/secrets.yml', "\n" + "  admin_name: First User\n  admin_email: user@example.com\n  admin_password: changeme", :after => "development:"
      inject_into_file 'config/secrets.yml', "\n" + "  admin_name: <%= ENV[\"ADMIN_NAME\"] %>\n  admin_email: <%= ENV[\"ADMIN_EMAIL\"] %>\n  admin_password: <%= ENV[\"ADMIN_PASSWORD\"] %>", :after => "production:"
      append_file 'config/application.yml', "ADMIN_NAME:First User\nADMIN_EMAIL:user@example.com\nADMIN_PASSWORD:changeme\n"
      gsub_file 'config/initializers/devise.rb', /'please-change-me-at-config-initializers-devise@example.com'/, "'no-reply@' + Rails.application.secrets.domain_name"

      copy_file destination_root + '/config/application.yml', destination_root + '/config/application.example.yml'

      copy_from_repo 'db/seeds.rb', :repo => 'https://raw.github.com/RailsApps/rails-devise/master/'
      copy_from_repo 'app/services/create_admin_service.rb', :repo => 'https://raw.github.com/RailsApps/rails-devise-pundit/master/'

      append_file 'db/seeds.rb' do <<-FILE
# Environment variables (ENV['...']) can be set in the file config/application.yml.
# See http://railsapps.github.io/rails-environment-variables.html
FILE

      inject_into_file 'app/services/create_admin_service.rb', "        user.confirm!\n", :after => "user.password_confirmation = Rails.application.secrets.admin_password\n"
      run 'bundle exec rake db:migrate'
      generate 'devise_invitable user'

      run 'bundle exec rake db:seed'

      generate 'layout:devise bootstrap3 -f'

      generate 'layout:navigation -f'
      ```



## Setup a new application using the [Rails App Composer](https://github.com/RailsApps/rails_apps_composer)

> Ideas taken form this [Tutorial](https://github.com/RailsApps/rails_apps_composer/wiki/tutorial-rails-apps-composer)

* Create a new [[MySQL]] user for the application using [[phpMyAdmin]]:

  [[images/phpMyAdmin_AddApplicationUser.png]]

* Create a default file: `$HOME/tmp/RailsAppTemplate.yml`

```Yaml
recipes:
- admin
- deployment
- devise
- email
- email_dev
- extras
- frontend
- gems
- git
- init
- locale
- readme
- roles
- setup
- tests

prefs:
  :admin: rails_admin
  :deployment: capistrano3
  :authentication: devise
  :devise_modules: invitable
  :email: smtp
  :mailcatcher: yes
  :mail_view: yes
  :disable_turbolinks: false
  :ban_spiders: yes
  :git: yes
  :github: false
  :local_env_file: figaro
  :quiet_assets: yes
  :better_errors: yes
  :pry: yes
  :rubocop: yes
  :form_builder: simple_form
  :frontend: bootstrap3
  :dev_webserver: passenger
  :prod_webserver: same
  :database: mysql
  :drop_database: yes
  :skip_seeds: yes
  :rvmrc: false
  :templates: haml
  :tests: rspec
  :continuous_testing: guard
  :authorization: pundit
  :locale: de
  :dashboard: none
  :integration: cucumber
  :fixtures: factory_girl

gems:
- "'rails_admin_pundit', :github => 'sudosu/rails_admin_pundit'"

args:
  :skip_test_unit: yes
  :skip_active_record: false
```

* Create a template file based on the default file: `$HOME/tmp/RailsAppTemplate.rb`

```bash
rails_apps_composer template $HOME/tmp/RailsAppTemplate.rb -d $HOME/tmp/RailsAppTemplate.yml
```

* Use the template to create a new Rails application

> **ATTENTION**: currently the _default_ file does not produce the same result as manual setup using the same selections.


> If prompted to define the _MySQL_ user, please answer the question. Otherwise you will not be prompted to enter the password.

```bash
cd $HOME

# create application directory
mkdir -p RubyOnRails/RailsAppTemplate
cd RubyOnRails/RailsAppTemplate

# use a specific ruby version and a dedicated gems
rvm use ruby-2.2.3@RailsAppTemplate --ruby-version --create

# use rails composer to create a new application
gem install rails
gem install rails_apps_composer

# use the template file to create the application
# rails new . -m $HOME/tmp/RailsAppTemplate.rb

rails_apps_composer new .
```


## Used features

* Authentication: [Devise](https://github.com/plataformatec/devise) with [invitable module](https://github.com/scambra/devise_invitable)
* Authorization: [Pundit](https://github.com/elabs/pundit)
* Administration interface: [Rails Admin](https://github.com/sferik/rails_admin)
* Web server: [[Phusion Passenger]]
* Data base: [[MySQL]]
* Frontend: [Bootstrap 3](https://github.com/twbs/bootstrap-sass) and [Simple Form](https://github.com/plataformatec/simple_form) with [Haml](http://haml.info) based templates
* Integration testing: [Cucumber](https://github.com/cucumber/cucumber-rails)
* Runtime environment: [Figaro](https://github.com/laserlemon/figaro)
* Repository: [[Git]]