In the end, I used SVM (kernel=radial, gamma=0.004, cost=4) with 271 predictors.

* leaderboard logloss = 1.142
* estimated logloss = 1.19
* estimated accuracy = 67.09%

This is the general method I used to create the model:
 1. roughly evaluate new predictors by fitting RF with 500 trees
 2. perform variable selection using RF's importance plots
 3. tune SVM's parameters on predictors subset