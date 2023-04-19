# Introduction
This section of the wiki will provide information on the various algorithms used while carrying out an initial data analysis. Each algorithm will be described in its own section. 

#k-Nearest Neighbors
The k-nearest neighbours algorithm is also referred to as `K-NN` or `kNN`. 

`KNN` is a non-parametric, supervised learning classifier, which uses proximity to make classifications or predictions around the grouping of an individual data point. The `KNN` algorithm can be used foe regression tasks, it is prominently used for classification `[1]` (and this is the context in which we will examine it). The K-Nearest Neighbours algorithm is one of the simplest, but most commonly used classifiers used in supervised learning `[2]`.

The KNN algorithm does not technically train a model to make predictions, instead, an _observation_ is predicted to be the class of that of the largest portion of the _k_ nearest observations `[2]`. 

When looking at classification problems, each class is assigned a label, and the label is assigned based on the label most commonly appearing around a given data point. It is important to keep in mind that this while this process is referred to as a majority vote, this is not technically true - a majority vote would suggest greater than 50% is required to assign a label, but, this is not the case. For example, if a grouping contained four labels: `label1`, `label2`, `label3` and `label41`, with each label having the following percentages: `label1`: 35%, `label2`: 15%, `label3`: 25%, `label4`: 25%, we can see that `label1` will be the label assigned to the group. 

## Distances
The goal of KNN is to determine the group of neighbours, to do this, the algorithm needs to determine distances. The process starts with a query point. The distance from a query point to its neighbours is determined

# Sources
[1] IBM, "What is the k-nearest neighbours algorithm?," [Online]. Available: https://www.ibm.com/uk-en/topics/knn. [Accessed 12 2 2023].      
[2] C. Albon, Machine Learning with Python Cookbook, O'Reilly Media, Inc., 2018.  

[x] https://sebastianraschka.com/pdf/lecture-notes/stat479fs18/02_knn_notes.pdf 
