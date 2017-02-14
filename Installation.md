# Installation

These following steps *should* work to setup. But I might have missed something..

From the root directory of the repository:

1. Install RVM stable with ruby (RVM reload may be necessary):

  `\curl -sSL https://get.rvm.io | bash -s stable --ruby`
  `rvm install 2.2 --default`

1. Install Bundler & Install Ruby Gem Dependency Files

  `gem install bundler && bundle install`

1. Install Node.js 6.1 (with NPM)

  `https://nodejs.org/en/download/package-manager/`

  In my case for Linux Mint
  ```
  curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

1. NPM Dependencies

  `npm install --no-optional`

1. Launch Jekyll Server/Browser-Sync/Website

  `gulp`
