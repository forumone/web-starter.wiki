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
  - `tasks` -- where the Grunt tasks are located
    - `tasks/config` -- configuration for Grunt tasks
    - `tasks/register` -- Grunt tasks consisting of sequences of other tasks

## Process sequences/workflows and summaries

### Building the local development environment
When `vagrant up` is run it generally executes the following:

1. Launch VM
  - Map ports
  - Sync folders
2. Run `puppet/shell/pre-provision.sh`
  - Run `puppet/shell/custom/pre-provision.sh` if it exists
3. Run `puppet/shell/librarian-puppet-install.sh`
  - Install `makecache`
  - Install `git`
  - Install `ruby-devel`
  - Install `sqlite`
  - Install `sqlite-devel`
  - Install `bundler`
  - Use `bundler` to install gems from `puppet/shell/Gemfile`
  - Run `librarian-puppet`
4. Run Puppet provisioner
5. Run `puppet/shell/post-provision.sh`
  - Use `bundler` to install gems if there is a `Gemfile` file
  - Use NPM to install Node.js packages if there is a `package.json` file
  - Use `bower` to install packages if there is a `bower.json` file
  - Run `puppet/shell/custom/post-provision.sh` if it exists

### Building the project
The Grunt tasks are contained in the `tasks` directories. When `grunt` is run it generally executes the following Grunt tasks in order:

1. `build`
  1. `buildStyles`
    1. `compass` -- executes Compass compilation
  2. `buildPatternlab`
    1. `copy:patternlabStyleguide` -- copies Patternlab style guide into place
    2. `shell:patternlab` -- runs Patternlab compilation
2. `simple-watch`
  - `watch:compass` -- watches SCSS files and then runs `compass` task
  - `patternlab` -- watches Patternlab source files and then runs `shell:patternlab` task

### Deploying the project
When you run `cap [stage] deploy` the following Rake tasks are run in order:

1. `deploy` - beginning
  - `web:load_platform` - load appropriate platform file
  - `deploy:ensure_stage`
  - `deploy:set_shared_assets`
2. `deploy:starting` - start a deployment, make sure everything is ready
  - `deploy:check` - check pre-requisites on server
3. `deploy:started` - started hook (for custom tasks)
  - `web:add_build` - run build tasks if not ignoring rsync staging
4. `deploy:updating` - update server(s) with a new release
  - `deploy:symlink:shared` - create symlinks for shared folders
  - `deploy:bundle` - run bundler
5. `deploy:updated` - updated hook
  - `deploy:migrate` - run associated migration tasks
  - `deploy:compile_assets` - run associated asset compilation tasks
  - `deploy:normalize_assets` - run associated asset normalization tasks
6. `deploy:publishing` - publish the new release
  - `deploy:symlink:release` - symlink release into place
  - `deploy:symlink:web` - symlink web root
  - `deploy:symlink:settings` - symlink settings files
7. `deploy:published` - published hook
8. `deploy:finishing` - finish the deployment, clean up everything
  - `deploy:cleanup` - remove old releases
9. `deploy:finished` - finished hook
  - `deploy:log_revision` - log revisions
  - `web:restart` - clear Varnish

### Updating web-starter
**Do not update the generator via yeoman's "update your generator" option** - this doesn't work since it is a linked module

1. In your generator-web-starter repo directory:
  1. `git pull`
  2. `npm link`
  3. `npm update`
2. In your project directory:
  1. `yo generator-web-starter`
  2. Review file diffs, and check in
    - **Make sure you copy over any file customizations**
    - *PHPStorm's version control tool helps identify and copy these customizations*
  3. `vagrant provision` or `vagrant up --provision`


### What Jenkins does
Jenkins is a Continuous Integration (CI) server written in Java. There is typically a job per environment that handles building and deploying the project to that environment. In order to do that it listens to web-hooks generated from post-receive hooks on the repository and then triggers the appropriate job based on the branch. When it receives the web-hook Jenkins generally executes the following in order:

1. Pull changes in the branch to the workspace
2. Run `npm install`
3. Run `bundle install` using `rbenv` -- typically using Ruby 1.9.3-p484
4. Run `grunt build`

If a success message is received as the output of `grunt build` it then runs:
1. `bundle exec cap [stage] deploy`
2. Optionally tags and pushes the tag to the remote -- generally only done on the production branch

The results are then pushed to HipChat.

## Helpful resources