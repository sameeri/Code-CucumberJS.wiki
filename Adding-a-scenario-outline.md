### Scenario vs Scenario outlines

We could easily add a set of examples to our addition scenario. The trick is to use a different type of scenario. Namely, a scenario outline. The scenario outline describes all the test cases in a tabular format. The column names are used for substituting values.


Let's look at an example scenario outline. We shall go from specifying multiple scenarios of the addition behavior of our calculator to one scenario outline with multiple examples.


![Multiple scenarios addressing the addition behavior](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/getting_started/a_new_feature.PNG)

![A scenario outline describing multiple examples to test the addition behavior](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/scenario_outline/replacing%20%20multiple%20scenarios%20with%20a%20scenario%20outline.PNG)


If i go ahead and run cucumber at this point of time, nothing should have changed. The step definitions are all similar. We have already implemented them. Also we have already implemented the addition behavior of the Calculator system. So it should all be green.

![The new scenario outline that addresses addition behavior is green.](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/scenario_outline/scenario%20outline%20is%20green.PNG)