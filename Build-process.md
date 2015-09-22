# About Grunt
There are often a number of items in a project that need to get converted from one form to another. This includes things like:
* Compiling Sass to CSS
* Compiling TypeScript to Javascript
* Converting Markdown to HTML
* Minimizing images
* etc.

For processes like this the Web Starter Kit uses [Grunt](http://gruntjs.com). Grunt is a build tool that uses a declarative syntax to define and configure tasks. Each task has a specific set of configuration and inputs and performs a specific action.

# Folder structure
The Grunt tasks are arranged in the ```tasks``` directory. Inside there are two sub-directories, ```config``` which is used to provide configuration for NPM loaded tasks and ```register``` which provides new compound tasks. For example, one typical task to be run would be ```grunt build``` to execute a full build of the project. So there is a ```build.js``` file in ```tasks/register```. Inside that file is:

```
module.exports = function (grunt) {
	grunt.registerTask('build', [
		'buildStyles',
		'buildPatternlab'
	]);
};
```

So ```grunt build``` runs the tasks for ```buildStyles``` and then ```buildPatternlab``` -- both of which you'll find inside ```tasks/register```. Looking at ```buildStyles.js``` we have:

```
module.exports = function (grunt) {
  // Test the build mode to use by checking the --prod CLI flag
  var environment = (grunt.option('prod') || grunt.option('production')) ? 'stage' : 'dev';

  grunt.registerTask('buildStyles', [
    'compass:' + environment
  ]);
};
```

This task then triggers the compass build tasks defined by the ```grunt-contrib-compass``` NPM module.

Note that the file ```tasks/register/default.js``` contains the set of tasks to be run when no other tasks are defined. So in general running ```grunt``` will trigger the build and then any watches that have been defined in ```tasks/config/watch.js```.

# Extending build process
Depending on the project there may be a need to add additional steps to the build process. This can be accomplished in 3 steps:

1. Add the NPM module -- this can generally be accomplished by running ```npm install [module] --save-dev``` which will install the module and add it as a dependency in the ```package.json``` file
2. Configure the Grunt plugin -- create a new file in ```tasks/config``` for that new module; each file should provide a ```module.exports``` that takes the ```grunt``` object and merges in configuration appropriate for that plugin as well as loading the NPM module; see https://github.com/forumone/web-starter/blob/1.1.x/tasks/config/shell.js for example
3. Add the task to the build process -- ```grunt build``` should act as a single facade to the build process itself so if the task needs to be run to set up either the local or remote environment it should be added to the ```tasks/register/build.js``` array of tasks; if it would be a separately executed command in order to perform other ad-hoc actions you can create a new task in ```tasks/register``` to call it