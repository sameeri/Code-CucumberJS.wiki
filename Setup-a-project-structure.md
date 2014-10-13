### Setup a project structure

For us this means we have a `'features'` folder. That in turn has `support` and `step_definitions`.

We have files that are common to our projects. Files like `.gitignore`, `.jshintrc`, `package.json`

Since we only need cucumber-js, chai and gulp let's just add those dependencies.


```json
{
    "name": "cucumber-js-experiments",
    "version": "0.0.0",
    "author" : "Sameeri Marryboyina",
    "dependencies": {
        "lodash": "2.4.x"
    },
    "devDependencies": {
        "gulp": "3.5.x",
        "cucumber" : "0.4.x",
        "chai" : "1.9.x",
        "sinon" : "1.10.x"
    }
}

```

We have files to support our build system. Since we use gulp, we shall have a `gulpfile.js`

```js
'use strict';
var gulp = require('gulp'),
    child_process = require('child_process');

var options = [ 'node_modules/cucumber/bin/cucumber.js',
    'features',
    '-r', 'features/step_definitions',
    '-f', 'pretty'];

function runSpecifications() {
    console.log('Now Running cucumber specifications');
    var cucumber = child_process.spawn('node', options)
        .on('exit', function() {
        });
    cucumber.stdout.on('data', function(d) {
        console.log(String(d));
    });

    cucumber.stderr.on('data', function(d) {
        console.error(String(d));
    });
}

gulp.task('bdd-spec', runSpecifications);
gulp.task('gulp-ci', ['bdd-spec']);
gulp.task('default', ['bdd-spec']);

```

Make an `npm install`.

```sh
$ npm install
```