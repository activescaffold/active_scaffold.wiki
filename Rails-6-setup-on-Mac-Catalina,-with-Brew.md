These notes should work to build a new Rails6 project, using Active Scaffold, on a Mac.  Tested by D. Bulgatz using Catalina, 10.15.7 with mysql 5.7, using Brew to install Ruby, mysql, and dependencies

Basic setup of Brew and Bundler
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

