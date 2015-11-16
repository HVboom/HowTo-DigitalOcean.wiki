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
  :templates: haml
  :tests: rspec
  :continuous_testing: guard
  :authorization: pundit
  :locale: de
  :dashboard: none
  :integration: cucumber
  :fixtures: factory_girl

gems:

args:
  :skip_test_unit: yes
  :skip_active_record: false
```

* Create a template file based on the default file: `$HOME/tmp/RailsAppTemplate.rb`

```bash
rails_apps_composer template $HOME/tmp/RailsAppTemplate.rb -d $HOME/tmp/RailsAppTemplate.yml
```

* Use the template to create a new Rails application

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
rails new . -m $HOME/tmp/RailsAppTemplate.rb 
```
