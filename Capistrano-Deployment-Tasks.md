In addition to the default deployment tasks provided by Capistrano, web-starter defines a variety of custom tasks for use in the deployment process depending on the platform in use.

These custom tasks are defined within the `/lib/capistrano` directory.

### `drush.rake`

```
# A set of tasks to trigger Drush on the remote system during deployment
#
# Tasks:
# - :initialize: Creates a ~/.drush directory and copies aliases from the release
# - :sqlsync: Copies a database from a remote Drupal site, assumes ENV['source'] provided which is a drush alias
# - :rsync: Copies files from a remote Drupal site, assumes ENV['source'] provided which is a drush alias
# - :sqldump: Dumps the database to the current revision's file system
# - :cc: Clears the entire Drupal cache
# - :update: Runs all pending updates, including DB updates, Features and Configuration -- if set to use those
# - :updatedb: Runs update hooks
# - :features:revert: Reverts Features, which may be all Features or just Features in particular directories
# - :configuration:sync: Synchronizes Configuration and loads it from the Data Store to the Active Store
# - :sapi:reindex: Clear Search API indexes and reindex each
#
# Variables:
# - :drupal_features: Whether the Features module is enabled -- defaults to TRUE
# - :drupal_cmi: Whether the Configuration module is enabled -- defaults to FALSE
# - :drupal_features_path: Path(s) to scan for Features modules, if empty reverts all Features -- defaults to empty
# - :drupal_db_updates: Whether to run update hooks on deployment -- defaults to TRUE
```

### `web.rake`

- `web:load_platform`
- `web:add_build`
- `web:run_build`
- `web:build` - "Run application build scripts"
- `web:varnish:ban` - "Ban all URLs for a site"
- `web:restart` - "run any tasks after deployment"
- `deploy:install` - "Installs current platform on remote host"
- `deploy:symlink` - "Set application webroot"
- `deploy:symlink:settings`
- `deploy:cleanup` - "Clean up old releases"
- `deploy:cleanup_rollback` - "Remove and archive rolled-back release"
### `wpcli.rake`

These tasks are focused around manipulation of Wordpress site deployments using wp-cli.

- `wpcli:dbexport`
- `wpcli:wpcfm:pull`
- `wpcli:update`