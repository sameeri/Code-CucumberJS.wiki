### Setup a project structure

For us this means we have a 'features' folder. That in turn has "support" and "step_definitions".

We have files that are common to our projects. Files like .gitignore, .jshintrc, package.json

Since we only need cucumber-js, chai and gulp let's just add those dependencies.

![package.json file ](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/setting_up_project_structure/setup%20dependencies.PNG)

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

We have files to support our build system. Since we use gulp, we shall have a gulpfile.js

![Initial gulp setup](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/setting_up_project_structure/setup%20a%20gulp%20task.PNG)

Make an npm install.

```shell
npm install
```