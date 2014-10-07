## Start to finish of a simple feature implementation

Given I want to use cucumber-js

When I start using it

Then What should i do

***

### Setup a project structure

For us this means we have a 'features' folder. That in turn has "support" and "step_definitions".

We have files that are common to our projects. Files like .gitignore, .jshintrc, package.json

Since we only need cucumber-js, chai and gulp let's just add those dependencies.

![package.json file ](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/setting_up_project_structure/setup%20dependencies.PNG)

We have files to support our build system. Since we use gulp, we shall have a gulpfile.js

![Initial gulp setup](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/setting_up_project_structure/setup%20a%20gulp%20task.PNG)

Make an npm install.

```shell
npm install
```

### 