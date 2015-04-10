There are 30,336 training observations and 130,400 test observations. Both the training and test sets have roughly the same distribution, which is unbalanced across the 121 classes. Indeed, the smallest class has only 9 observations, while the largest has 1,979.

Since the goal is to minimize logloss rather than to pay equal attention to all classes, we choose not to use balanced samples while building our models.

In this project, we need to create our own predictors. See the "Predictors" page for details.
