These notes should work to build a new Rails6 project, using Active Scaffold, on a Mac.  Tested by D. Bulgatz using Catalina, 10.15.7 with mysql 5.7, using Brew to install Ruby, mysql, and dependencies

### Basic setup of Brew and Bundler
```
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
brew update
brew install node
brew install yarn

brew install rbenv
rbenv install 2.7.1
gem install bundler
Successfully installed bundler-2.2.11gem install rails -v 6.0.3.5
```
### Installing mysql2 Gem
```
gem install mysql2  -v '0.5.3' -- \
--with-mysql-config /usr/local/Cellar/mysql@5.7/5.7.29/bin/mysql_config \
--with-cppflags=-I/usr/local/opt/openssl@1.1/include \
--with-ldflags=-L/usr/local/opt/openssl@1.1/lib
```

Create a folder for your application
```
mkdir rails6app
cd rails6app/
```

### Fix Default version of bundler
This may be necessary to not use an old/default version of bundler.  It was for me.
```
gem update --system
```
### Create the Rails app
setup for mysql, and with a specified version of Rails (Must be Pre 6.1)
```
#create the new Rails app
rails _6.0.3.5_ new myapp -d mysql
```

### setup the application for Active Scaffold
```
#Add to Gemfile
gem 'active_scaffold', '3.6.0.rc2'
gem 'jquery-rails'

#For Export to excel, add these
gem "active_scaffold_export"
gem 'caxlsx'
gem 'caxlsx_rails'

#run Bundle install
bundle install
```
### Create app/assets/javascripts/application.js, 
The new architecture has moved the javascript folder and renamed it!
```
//= require jquery
//= require jquery_ujs
//= require_tree .
//= require active_scaffold
```
### Precompile the application.js
config/initializers/assets.rb
```
Rails.application.config.assets.precompile += %w( application.js )
```
