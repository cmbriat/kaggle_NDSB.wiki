This is my approach to the [National Data Science Bowl](https://www.kaggle.com/c/datasciencebowl) as part of team "wanda." While I was in charge of building the predictive models, my teammate was in charge of creating the predictors.

The goal was to classify plankton images within 121 categories, while minimizing logloss (defined [here](https://www.kaggle.com/c/datasciencebowl/details/evaluation)). Although minimizing logloss and maximizing prediction accuracy are correlated, they are not equivalent. The logloss function severely punishes confidence in incorrect predictions.

There were 30,336 training observations and 130,400 test observations. Both the training and test sets had roughly the same distribution, which was unbalanced. Indeed, the smallest class had only 9 observations, while the largest had 1,979.

![df](file:///C:/Users/cactus/Desktop/kaggle/images/acantharia_protist/64.jpg)