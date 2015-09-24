**TO DO**: More coming soon...

## Tools and languages being used
### Local development / Virtual machine
  - [Vagrant](https://docs.vagrantup.com/v2/)
    - [Puppet](http://docs.puppetlabs.com/puppetserver/latest/)
      - [Hiera](http://docs.puppetlabs.com/hiera/latest/)
      - [Librarian](https://github.com/rodjek/librarian-puppet)

### Build process
  - [Grunt](http://gruntjs.com/getting-started)

### Deployments
  - [Capistrano](http://capistranorb.com/)
    - [Rake](http://rake.rubyforge.org/)

### Continuous integration
  - [Jenkins](https://jenkins-ci.org/)

### Dependency management
  - [Librarian](https://github.com/rodjek/librarian-puppet) -- Puppet
  - [Bundler](http://bundler.io/) -- Ruby
  - [NPM](https://www.npmjs.com/) -- Node.js
  - [Bower](http://bower.io/) -- Client libraries

### Other tools
  - [Sass](http://sass-lang.com/documentation/file.SASS_REFERENCE.html)
    - [Compass](http://compass-style.org/help/)
    - [SingularityGS](http://singularity.gs/)
    - [Patternlab](http://patternlab.io/)

## Project dependencies and interrelations

  - [forumone/generator-web-starter](https://github.com/forumone/generator-web-starter)
    - [forumone/generator-web-starter-drupal](https://github.com/forumone/generator-web-starter-drupal)
    - [forumone/generator-web-starter-wordpress](https://github.com/forumone/generator-web-starter-wordpress)
    - [forumone/generator-web-starter-puppet](https://github.com/forumone/generator-web-starter-puppet)
    - [forumone/generator-web-starter-capistrano](https://github.com/forumone/generator-web-starter-capistrano)
  - [forumone/puppet-forumone](https://github.com/forumone/puppet-forumone)
    - [puppetlabs/apache](https://github.com/puppetlabs/puppetlabs-apache)
    - [puppetlabs/apt](https://github.com/puppetlabs/puppetlabs-apt)
    - [puppetlabs/concat](https://github.com/puppetlabs/puppetlabs-concat)
    - [puppetlabs/ruby](https://github.com/puppetlabs/puppetlabs-ruby)
    - [stahnma/epel](https://github.com/stahnma/puppet-module-epel)
    - [puppetlabs/firewall](https://github.com/puppetlabs/puppetlabs-firewall)
    - [thias/memcached](https://github.com/thias/puppet-memcached)
    - [fsalum/redis](https://github.com/fsalum/puppet-redis)
    - [puppetlabs/nodejs](https://github.com/puppetlabs/puppetlabs-nodejs)
    - [thias/php](https://github.com/thias/puppet-php)
    - [alup/rbenv](https://github.com/alup/puppet-rbenv)

## Project organization
The file structure is divided up into various folders used by different tools. The include:
  - `capistrano` -- contains Rake tasks used by Capistrano that are optionally included during the deployment process
  - `config` -- contains configuration files for Capistrano, `deploy.rb` is general configuration and the files inside `deploy` are specific to each deployment stage
  - `examples` -- contains examples of configuration used by various platforms
  - `lib/capistrano/tasks` -- contains Rake tasks for Drush, WP-CLI and general tasks for the Web Starter Kit
  - `patches` -- where patches for the platform should be stored
  - `public` -- the public web root for the site
  - `puppet` -- configuration for Puppet
    - `puppet/shell` -- shell provisioners for VM; used to setup VM environment before and after Puppet
      - `puppet/shell/custom` -- shell provisioners specific to this project; often used to copy configuration files for the platform into the correct location
    - `puppet/manifests` -- starting location for Puppet configuration
      - `puppet/manifests/hieradata` -- Hiera files for host, platform and project itself
        - `puppet/manifests/hieradata/hosts` -- Hiera configuration for supported hosts
        - `puppet/manifests/hieradata/platforms` -- Hiera configuration for supported platforms
        - `puppet/manifests/hieradata/sites` -- Hiera configuration for project

## Process sequences/workflows and summaries

### Building the local development environment

### Building the project

### Deploying the project

### What Jenkins does

## Helpful resources