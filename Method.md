In the end, we used SVM with 271 predictors.

* [leaderboard](http://www.kaggle.com/c/datasciencebowl/leaderboard) logloss = 1.14
* estimated logloss = 1.19
* estimated accuracy = 67.09%

I used cross-validation with 5 folds to get the estimates.


Here is a brief overview of how I arrived at this model.

First, I familiarized myself with the data using basic predictors and KNN. This is where I decided to keep an unbalanced training set, among other things. Then, I moved on to other models, including LDA, decision trees, random forests, hybrids, and SVM. SVM performed significantly better than the other models, but I noticed that its results correlated with the results of RF. Since RF was more time efficient to run, I decided to use RF for predictor evaluation and selection before tuning SVM. Of course, this was an iterative process, especially since we needed to create our own predictors. To guide this process, I analysed which classes suffered from poor performance, as well as which specific images were misclassified.

