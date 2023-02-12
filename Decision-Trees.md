# Introduction

## Decision Trees

## Cross Validation
Cross validation is a statistical method used to estimate how well  ML models preform. 

### k-Fold Cross Validation
Cross validation is a resampling procedure used to evaluate an ML model on a limited data set. The `k` parameter refers to the number of groups that a given data sample is split into. Cross validation uses a limited sample in order to estimate how the model is expected to perform in general when used to make predictions on data not used during the training of the model.

The algorithm used for k-fold cross validation is:
1. Random;y shuffle the data set
2. Split the data set into k-groups
3. For each group 
    * Use a group as a hold-out which will be used as a test data set
    * Take the remaining groups as a training data set
    * For the model on the training set
    * Retain the evaluation scores
4. Summerise the performance of the model using the sample of model evaluation scores




