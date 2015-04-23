In the end, we used SVM with 271 predictors.

* [leaderboard](http://www.kaggle.com/c/datasciencebowl/leaderboard) logloss = 1.14
* estimated logloss = 1.19
* estimated accuracy = 67.09%

I used cross-validation with 5 folds to get the estimates.


Here is a brief overview of how I arrived at this model.

First, I familiarized myself with the data using basic predictors and KNN. This is where I decided to keep an unbalanced training set. Balancing the training set is useful when we want to pay equal attention to all classes, but since the goal here was to minimize logloss rather than maximize accuracy evenly across classes, we could obtain better results by keeping the training set unbalanced. Indeed, the loss incurred from neglecting small classes was outweighed by the gain of focusing on large classes. Of course, this was only possible because the test distribution was roughly the same as the training distribution.

Then, I tried several models to see which fit the data more closely. After KNN, I tested LDA, decision trees, random forests (RF), a hybrid of KNN and RF, and SVM. SVM performed significantly better than the other models, so it became the candidate for the final model. SVM was also one of the most computationally expensive models, but I noticed that its results correlated with the results of RF, which took about half the time to run. To be able to test a lot of predictors more efficiently, I decided to use RF for predictor evaluation and selection before tuning SVM.

Predictor evaluation was a big part of this project since we needed to create our own predictors. To guide the creation of new predictors, we relied on several methods. First we looked at confusion charts and accuracy and logloss statistics to see which classes didn't perform well, which classes were mistaken for one another, and even which specific images where misclassified. We also created artificial predictors to test which properties for new predictors were desired. For example, was it better to aim for predictors specializing in distinct classes, or overlapping predictors that would separate classes more broadly? Also, what amount of noise could we afford in our predictors? In the end, we decided that our specialized predictors didn't add enough value, probably because they didn't affect enough classes.

To help with predictor selection, I mainly used importance plots produced by RF. I looked for natural breaks in the predictors' contributions to decreasing the Gini Index, and tested which subset of predictors yielded the best logloss by successively removing the worst predictors. 

Of course, this was an iterative process, especially since we needed to create our own predictors. To guide this process, I analysed which classes suffered from poor performance, as well as which specific images were misclassified.

