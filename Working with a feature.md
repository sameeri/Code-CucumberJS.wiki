Let's create a sample feature file. This feature file has two scenarios.

```gherkin_en
Feature: Add Numbers
  As a user of the calculator
  I want to add 2 numbers

  Scenario: Add 2 small numbers
    Given A calculator
    And the calculator is clear
    When I add 5 and 6
    Then the result should be 11

  Scenario: Add 2 big numbers
    Given A calculator
    And the calculator is clear
    When I add 56 and 67
    Then the result should be 123
```

When we run cucumber-js, it helps us out to add step definitions.

![Cucumber helps is build out the step definitions](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/cucumberjs_helping%20out%20with%20steps.PNG)

Let's add step definitions.

![Add the step definitions to a new file](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/add_step_definitions.PNG)

Our project structure should look something like this.

![Observing project structure](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/add_structure_to_the_project.PNG)

When we add step definitions to the step definition file, we can run cucumber.

![Cucumber throws an error since we didn't put our steps in a module](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/error-step%20definitions%20not%20exported%20as%20module.PNG)

Cucumber-js runs on top of node. So it follows the CommonJs module system. Make sure you export your step definitions as a module. Otherwise, cucumber won't run.

![Making sure steps are defined inside a function and that is exported](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/exporting%20step%20definions%20as%20a%20module.PNG)

We can now run cucumber and it should show some output. Let's see if arguments are being passed correctly..

![Making sure arguments are being passed](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/making%20sure%20arguments%20come%20back%20correctly.PNG)

Notice how the callback method passed. If everything has been implemented in a certain step, invoke 'callback'. Else, invoke 'callback.pending'

![Invoking callback to mark the completion of a step](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/calling%20the%20callback%20function%20to%20indicate%20the%20step%20completion.PNG)