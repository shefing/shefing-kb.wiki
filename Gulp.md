## What is gulp

Gulp is buildtool (aka called task runner) for JS projects, just as [make](https://www.gnu.org/software/make/) (that is the ancestor of all build automation utilities, [gradle](https://gradle.org/) (that replaced [maeven](http://maven.apache.org/http://maven.apache.org/) and [ant](http://ant.apache.org/), [rake](https://github.com/ruby/rake) (that is for Ruby), and many other (see [comparison](https://en.wikipedia.org/wiki/List_of_build_automation_software#Comparison_of_build_automation_software)).


In simple english Gulp is a toolkit that helps you automate painful or time-consuming tasks in your development workflow. For web development it can help you by doing CSS preprocessing, JS transpiling, minification, live reloading, and much more.

## npm vs bower vs browserify vs gulp vs grunt vs webpack

There is a great stackoverflow [post](http://stackoverflow.com/questions/35062852/npm-vs-bower-vs-browserify-vs-gulp-vs-grunt-vs-webpack) that bring clarity among all this overwhelming set of JS tools:

* [npm](https://www.npmjs.com) is the most popular and unavoidable JS packager and is actually the largest open source registry in the world!! It replaces [bower](https://bower.io/) and other tools

* gulp is a task manager and replace [grunt](http://gruntjs.com/)

* [webpack](http://webpack.github.io/docs/what-is-webpack.html) seems to be different and is used to package the application to make it easy to download. webpack takes modules with dependencies and generates static assets representing those modules. It seems replacing [browserify](http://browserify.org/).



## Getting start

1. Install gulp globally:

        sudo npm install -g gulp-sass --save-dev

2. Initialize your project directory:

        npm init

3. Install gulp in your project devDependencies:

        npm install --save-dev gulp

4. Create a **gulpfile.js** at the root of your project:

         var gulp = require('gulp');

         gulp.task('default', function() {    // place code for your default task here});

5. Run gulp:

         gulp

The default task will run and do nothing.

To run individual tasks, use ` gulp <task> <othertask>.`

#Common Gulp tasks

[Gulp-api](https://github.com/gulpjs/gulp/blob/master/docs/API.md) - Gulp comes with just four simple functions:

* gulp.task - defines your tasks. Its arguments are name, deps and fn.
* gulp.src - points to the files we want to use. It’s parameters are globs and an optional options object. It uses ._pipe_ for chaining it’s output into other plugins.
* gulp.dest - points to the output folder we want to write files to.
* gulp.watch - creates a watcher that will spy on files that are matched by glob which can be a glob string or array of glob strings.
Returns a pass through stream that will emit vinyl files (with additional event property) that corresponds to event on file-system.

These four simple functions, in various combinations offer all the power and flexibility of Gulp. In version 4.0, Gulp introduced two new functions: gulp.series and gulp.parallel. These APIs allow tasks to be run in series or in parallel.

These functions can transform an output to an input by using `<source>.pipe(<dest>)`...

Out of these four functions, the first three are absolutely essential for any Gulp file. allowing tasks to be defined and invoked from the command line interface. The fourth one is what makes Gulp truly automatic by allowing tasks to be run when files change.


[Gulp-clean](https://www.npmjs.com/package/gulp-clean) - This plugin will simply delete files for you, allowing you to get rid of old or transitional files. The first thing this gulpfile does is run gulp-clean on the production dist/ directory, just to make sure that nothing created in a previous build and later removed in app/ could be lingering around.

[gulp-browsersync](https://www.browsersync.io/docs/gulp) / [static-server](https://www.npmjs.com/package/static-server) - A simple http server to serve static resource files from a local directory.

[Gulp-jslint](https://www.npmjs.com/package/gulp-jslint) - The classic and strict javascript lint-tool for gulp.js

[Gulp-scss](https://www.npmjs.com/package/gulp-scss) - Gulp plugin for sass stylesheet compiler by standard approach


[Gulp-uglify](https://www.npmjs.com/package/gulp-uglify) - This plugin will minify your code by removing extra whitespace and other stuff that only matter to a human reader, not the browser. Pipe in the files you want it to operate on like normal.
 
Gulp have many additional plugins, to more explanation look at [gulp plugins](http://gulpjs.com/plugins/).
