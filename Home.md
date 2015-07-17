## Web Starter Kit

> Starting place for developing Drupal, Wordpress and other web applications.

For the most thorough usage and customization documentation have a look at the project's [documentation website](http://forumone.github.io/web-starter/).

To report any issues or request any support don't hesitate to post in the project's [issue queue](https://github.com/forumone/web-starter/issues).

## Getting started

Web starter is designed to be installed and updated with the [Yeoman generator](https://github.com/forumone/generator-web-starter). Follow the instructions there!

## Basic Architecture

Web-starter is a combined stack of Vagrant, puppet, grunt, and capistrano, designed as a development and deployment solution for Drupal and Wordpress sites.

### Capistrano

Capistrano offers deployment scripts for dev, stage, and live environments. We fire them automatically from Jenkins every time there is a commit to one of those branches. "cap dev deploy" is enough to deploy the development environment. 

### Vagrant/Puppet

Vagrant sets up a VirtualBox or VMWare-based local development environment for your project. It will download a base CentOS image, and configure it using Puppet. Puppet configurations are managed by Hiera, and are probably the only part of this you'd want to customize. 

The Hiera configuration is separated into Host, Platform, and Site(s). You declare the name of the Host and Platform you want to use at the top of puppet/manifests/init.pp . For example, this is how you declare that it will be Drupal, running on a Host configured like Acquia:

```
$platform = 'drupal'
$host = 'acquia'
```
You can create your own host and platform definitions by adding yaml files inside puppet/manifests/hieradata/hosts and puppet/manifests/hieradata/platforms . For more information on the file format, have a look at the Hiera documentation. 

Once Puppet builds the host and platform requirements, it configures sites on the virtualhost - one site for each file in puppet/manifests/hieradata/sites . 

For most use cases, the 'f1dev' Host, 'drupal' Platform, and existing 'localhost.localdomain.yml' Site should be fine. That creates a virtualhost accessible from http(s)://10.11.12.14/ , with a Drupal-configured Varnish up front and NGINX/php-fpm behind. Documents are served out of /vagrant/public .

Note that the /vagrant directory on the virtual machine is shared with your project root, so you can do most of your development locally.


### Grunt

Grunt handles post-build tasks, and is fired in both Capistrano and Vagrant builds. Whether the project is built for local development or deployment to a remote system, you have Grunt. Out of the box it is configured to compile SASS into CSS from Forum One's Drupal theme, gesso. The path to the theme is set in package.json's "themePath" variable.

Grunt will run every task inside the 'tasks' directory using the NPM [include-all](https://www.npmjs.com/package/include-all) package. See that package for its configuration information.