The suggested method for initial project setup is through our existing, [Yeoman project generator][generator-web-starter]. [Yeoman][] and this specific generator should be installed globally on the host system for project creation and updates. Further information regarding installation of [Yeoman][] or the generator may be found [here][generator-installation].

Alternatively, a project initially created via a clone of this [Web Starter repository][web-starter]. This is a more manual process with less automated guidance to configuring and customizing the project configuration, but it may be more desirable in cases of significant deviation from the standard [web-starter][] configuration options.

## Using the project generator

### Generating a new project

1. [Install the generator][generator-installation]
2. Create a project directory

  ```
  mkdir example-project
  cd example-project
  ```

3. Run the generator

  ```
  yo generator:web-app
  ```

4. Answer prompts to influence the generated configuration.
    - Choosing 'Basic' vs 'Advanced' will determine the depth of questions you are prompted for.

Once you've answered all of the prompts, the generator will clone the branch of [web-starter][] you selected and proceed to customize various templates based on your selections. The final product of the generated project will then be copied into place within your working directory.

In addition to the generated files, your answers to the generator prompts will be stored into the `.yo-rc.json` file at the root of the project. By committing this file to version control, the configuration used by the generator is recorded and may be pre-filled into the appropriate prompts when the generator is run later to update the [web-starter][] configuration.

### Updating an existing project via the generator

An existing project may be updated to use the latest release of [web-starter][] by running the generator within the root directory of the project. In the same way as setting up a new project, the generator will provide a series of prompts for customization of the generated code. If a `.yo-rc.json` file is available at the root of the project, the options recorded there will be pre-filled as defaults for each prompt for easy selection.

Following completion of the prompts, the generator will generate the customized files based on the latest [web-starter][] release. Once this is completed you will be provided with a series of conflicts to be resolved between the newly generated files and those that were already present.

As the generator walks through each conflict there is a utility provided for choosing whether to keep or discard the new changes. Any kept changes are written to the project directory, but there is no integration with any version control system that may be in place, so conflicts may also be resolved at this state if alternative tools are preferred.

After any changes to the configuration files are completed or downloaded to a local repository, the user will need to re-provision their virtual machine to ensure the latest changes are properly introduced. This may be completed in one of the following ways:

```bash
# Start a halted machine
vagrant up --provision

# Attempt provisioning on a currently running machine
vagrant provision

# Restart a running machine for more significant provisioning changes
vagrant reload --provision
```

## Cloning and Merging

### Initial project creation via cloning

In cases where use of the generator is not desired for whatever reason, a project may be initialized manually by cloning the [web-starter][] project and making all customizations separately. This process requires a more intricate understanding of configuration options within the project which may be found [here][web-starter-customization].

1. Find the repository in the appropriate VCS system and clone it locally.
2. Then add the repository for the web starter kit:

  ```
  git remote add web­-starter h​ttps://github.com/forumone/web­-starter.git
  ```

3. Pull the latest stable branch of the [web­-starter][] project and then commit it to your repository:

  ```
  git pull web­-starter 1.1.x
  git push origin master
  ```

### Updating an existing project via merge

The following steps assume setup using the steps detailed above with the [web-starter][] repository available at a remote labeled `web-starter`.

1. Fetch the latest stable branch of the [web­-starter][] project

  ```
  git fetch web­-starter
  ```

2. Merge the latest release branch into your project
  - Conflicts at this stage are likely to occur and should be reviewed carefully. All files that have been customized for the project specifically should be given special attention to avoid loss of any custom configuration.
  - Using the `--squash` option for the merge maintains a cleaner history for your project repository by compressing all changes to the [web-starter][] project into a single commit.

  ```
  git checkout -b web-starter-update stable
  git merge --squash web-starter/1.1.x
  ```

3. Commit the changes to your repository and share the updates appropriately.

  ```
  git checkout master
  git merge --no-ff web-starter-update
  ```

_**Note**: Use of feature branches, naming schemes, and any other version control workflow should be followed relative to the project being updated._

[generator-web-starter]: https://github.com/forumone/generator-web-starter
[Yeoman]: http://yeoman.io
[generator-installation]: https://github.com/forumone/generator-web-starter/blob/master/README.md
[web-starter]: https://github.com/forumone/web-starter
[web-starter-customization]: https://forumone.github.io/web-starter/localdev/