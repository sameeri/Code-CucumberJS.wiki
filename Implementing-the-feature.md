### Implementing the feature

Okay! Let's start implementing the Calculator feature.

We follow the "GWT" (Given, When, Then pattern) in our tests. Let's understand the context of our test. 


The feature says we have a calculator, when we use the add behavior, some result is expected. So, our Given, When, Thens make sense to us. In our Givens, we setup context. In our Whens, we perform actions or the necessary behavior and our Thens make assertions.

![Understanding the context of the test](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/understanding%20the%20structure%20of%20the%20tests.PNG)

Let's start implementing each step. We first implement the 'Given a calculator' step.

![Implementing the Given a calculator step](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/step1%20create%20the%20context%20object.PNG)

We don't have a Calculator in our system yet. Let's add that and require it.

![Creating the Calculator constructor function](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/initial%20ctor%20function%20for%20calculator.PNG)

![Requiring the Calculator in our specs](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/step2%20require%20and%20create%20ctor%20object.PNG)

Our step implementation is done. Now, let's move on to the next step.

![Setup context for the spec](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/step4%20setup%20test%20conditions.PNG)

This step wants the calculator to be cleared. Let's say Calculator always stores it's result in a result property. We shall clear it. And also add it to the Constructor function.

![Add a result to Calculator](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/ctor%20function%20for%20calculator%20with%20result.PNG)

After each step implementation make sure you change the callback.pending() invocation to the callback() invocation to mark a successful step.

Now, we move on to the behavior. Behaviors of a system are addressed in "When"s of the Gerkhin.

![Addressing the behavior.](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/step%205%20add%20the%20action%20or%20behavior%20intended.PNG)

At this point of time, if we run cucumber, it would fail. Since we don't have the behavior in the system yet.

![Adding behavior](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/ctor%20function%20for%20calculator%20with%20add%20behavior.PNG)

The next step is to make sure that the system behaves as expected. We assert all the expectations in the "Then"s.

![Making assertions](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/step%206%20asserting%20the%20result.PNG)

![Add behavior implemented](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/ctor%20function%20for%20calculator%20with%20add%20behavior.PNG)

The framework for assertion we have used here is 'chai'. Also, here we are adopting the 'should' style of assertion. Chai supports 'should', 'expect' and 'assert' - 3 styles. 

Notice that our assertions have arguments being transformed to numbers using parseInt(). This is very important since we would see errors from cucumber since expectations won't match. What happens is cucumber-js treats all arguments as "strings". We need to transform if our system expects numbers. In our example feature it certainly does.


![Cucumber throwing errors because expectations don't match](https://github.com/sameeri/cucumberjs-experiments/blob/develop/resources/images/the_tests/data%20error%20because%20inputs%20are%20not%20numbers%20but%20strings%20console%20log.PNG)


This is a known cucumber-js issue and is addressed [here](https://github.com/cucumber/cucumber-js/issues/45).