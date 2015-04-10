In the end, we used SVM (kernel=radial, gamma=0.004, cost=4) with 271 predictors.

* leaderboard logloss = 1.142
* estimated logloss = 1.285
* estimated accuracy = 65.13%

method:
 1. create new predictors
 2. fit RF with 500 trees (OOB estimates)
 3. decide which predictors to keep using RF and importance plots
 4. tune SVM parameters on leftover predictors (stratified sample estimates)