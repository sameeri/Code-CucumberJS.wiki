### Adding another scenario outline

Scenario outlines are good! We can specify multiple test conditions. Let's make sure Cucumber-js is okay with having multiple scenario outlines.

We already have one scenario outline for the '[addition](https://github.com/sameeri/cucumberjs-experiments/blob/master/features/Calculator_Addition_Using_Scenario_Outline.feature)' behavior.

We shall try to add more behavior to our calculator. Let's try adding a subtract functionality to our Calculator.

Our [subtraction](https://github.com/sameeri/cucumberjs-experiments/blob/master/features/Calculator_Subtraction_Using_Scenario_Outline.feature) specifications are listed out.

This is a new feature. Most of the steps are already implemented except the When part of this. And when we run cucumber-js, it reports us with the missing step.

![Cucumber reports missing steps](https://github.com/sameeri/cucumberjs-experiments/blob/master/resources/images/multiple_scenario_outlines/one%20missing%20step.PNG)

We can go ahead and add the missing step.

![Add the missing step](https://github.com/sameeri/cucumberjs-experiments/blob/master/resources/images/multiple_scenario_outlines/add%20the%20missing%20step.PNG)

If we run cucumber, status should now change to 'pending'.

![Status changes to pending](https://github.com/sameeri/cucumberjs-experiments/blob/master/resources/images/multiple_scenario_outlines/status%20changed%20to%20pending.PNG)

Let's go ahead and implement the step.

'''js


'''

Since there's no behavior called 'subtract' in our Calculator, a cucumber-js run should throw errors.
![Failure as the behavior is not implemented.](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/multiple_scenario_outlines/fail%20due%20to%20no%20implementation.PNG)

Let's add the behavior.

[https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/multiple_scenario_outlines/add%20behavior.PNG](Add missing behavior)

Since our behavior has nothing, it should fail cucumber-js, because now expectations will fail.

[https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/multiple_scenario_outlines/specs%20fail%20due%20to%20incorrect%20implementation.PNG](Incorrect implementation. We haven't written any code yet.)

Let's implement the behavior.

[https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/multiple_scenario_outlines/implement%20the%20subtract%20behavior.PNG](Implementing the behavior)

Everything should pass.

![All specs should pass.](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/multiple_scenario_outlines/passing.PNG)