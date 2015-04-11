Here I share with you my approach to the [National Data Science Bowl](https://www.kaggle.com/c/datasciencebowl).

The goal is to classify plankton images within 121 categories, while minimizing logloss (defined [here](https://www.kaggle.com/c/datasciencebowl/details/evaluation)). Here are some examples of the plankton images:



There are 30,336 training observations and 130,400 test observations. Both the training and test sets have roughly the same distribution, which is unbalanced across the 121 classes. Indeed, the smallest class has only 9 observations, while the largest has 1,979.

Note that in this project, we need to create our own predictors.