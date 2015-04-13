In the end, I used SVM with 271 predictors.

* leaderboard logloss = 1.142
* estimated logloss = 1.19
* estimated accuracy = 67.09%

Here is an overview of how I arrived at this model.

First, I familiarized myself with the data using basic predictors and KNN. Then, I tried other models, including LDA, decision trees, random forests, hybrids of KNN and RF, and SVM. SVM performed significantly better than the other models, but I noticed that its results correlated with the results of RF. Since RF took half the time as SVM, I decided to use RF for predictor selection (using importance plots) before tuning SVM.