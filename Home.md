Here I share with you my approach to the [National Data Science Bowl](https://www.kaggle.com/c/datasciencebowl).

The goal was to classify plankton images within 121 categories, while minimizing logloss (defined [here](https://www.kaggle.com/c/datasciencebowl/details/evaluation)). Although minimizing logloss and maximizing prediction accuracy are correlated, they are not equivalent. The logloss function punishes overly confident predictions in addiction to incorrect predictions.

There were 30,336 training observations and 130,400 test observations. Both the training and test sets had roughly the same distribution, which was unbalanced. Indeed, the smallest class had only 9 observations, while the largest had 1,979.

Note that in this project, we need to create our own predictors.