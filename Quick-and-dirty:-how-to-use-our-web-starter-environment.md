This is sample documentation that you can send to new (or external) developers to get them up and running on web-starter.

## The Repository

Our project repo is at

https://github.com/forumone/my-project

We have three key branches:

Master deploys to http://dev.my-project.byf1.com/. This is the "integration branch" where you test your work against all the other bleeding edge stuff that's going on.

Stable deploys to http://stable.my-project.byf1.com/. This is the staging branch, where we keep completed features. This is where we perform QA.

Live doesn't deploy anywhere right now, but later will go to http://my-project.byf1.com/. This is live. It should only receive direct merges from Stable, and the occasional hotfix.

The normal process is to branch off of Stable with a branch that includes the Redmine issue number in the beginning of the title. For example, 12345-create-content-types . If the feature takes a long time to develop, periodically merge Stable back in to stay up to date. When you think the feature is ready, merge into Master to test. When you KNOW it's ready, merge it into Stable. Always merge --no-ff .


## The Environment

Once you've cloned the repo, "vagrant up" will download and configure a VirtualBox VM for you. Inside the VM, the repo root is mapped to /vagrant . Since the directory is shared with the VM, you can develop locally using your normal tools and IDE.

The docroot is <repo root>/public . The site is accessible from your host computer at http(s)://10.11.12.14/  .

Any time you're inside the docroot, you get drush aliases for local, dev, staging, and live environments. They're stored in <repo root>/public/sites/all/drush/aliases.drushrc.php . 

You'll have to get a DB dump to get started. From inside the repo root:

``` bash
vagrant up # build and configure the virtual box
vagrant ssh # SSH into the virtual machine
cd /vagrant/public
grunt build # This compiles the site theme from SASS
drush sql-sync @my-site.staging @self -y
```

After that, every time you pull from remote, make sure to cd to the repo root and run run `grunt build && drush updb && drush fra --force -y`.

You can access the current Pattern Lab build at /pattern-lab . This is where we work on theming the site - CSS added here is also applied to the Drupal theme.

## The Site

Custom modules are almost always also Featurized with the components upon which they depend, so they all live in sites/all/modules/custom . We basically have one Feature per content type, plus extras for special areas of functionality. When you add new modules, please enable them with hook_update_N implementations in the most relevant module.

## File paths (for F1 hosting)

### Files
- Use sites/default/files

### Temp files
- Use /tmp

### Private files
If you need to use private files, add private to the linked_dirs array in deploy.rb:
- set :linked_dirs, %w[public/sites/default/files private]
-- This will create a private directory /shared/private, which gets symlinked to /current/private.
- Use ../private for your path