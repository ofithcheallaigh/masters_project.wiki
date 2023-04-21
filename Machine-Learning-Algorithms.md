# Introduction
This section of the wiki will provide information on the various algorithms used while carrying out initial data analysis. Each algorithm will be described in its section. 

#k-Nearest Neighbors
The k-nearest neighbours algorithm is also referred to as `K-NN` or `kNN`. 

`KNN` is a non-parametric, supervised learning classifier, which uses proximity to make classifications or predictions around the grouping of an individual data point. The `KNN` algorithm can be used for regression tasks, it is prominently used for classification `[1]` (and this is the context in which we will examine it). The K-Nearest Neighbours algorithm is one of the simplest, but most commonly used classifiers used in supervised learning `[2]`.

The KNN algorithm does not technically train a model to make predictions, instead, an _observation_ is predicted to be the class of that of the largest portion of the _k_ nearest observations `[2]`. 

When looking at classification problems, each class is assigned a label, and the label is assigned based on the label most commonly appearing around a given data point. It is important to keep in mind that while this process is referred to as a majority vote, this is not technically true - a majority vote would suggest greater than 50% is required to assign a label, but, this is not the case. For example, if a grouping contained four labels: `label1`, `label2`, `label3` and `label41`, with each label having the following percentages: `label1`: 35%, `label2`: 15%, `label3`: 25%, `label4`: 25%, we can see that `label1` will be the label assigned to the group. 

## Algorithm Steps
The high-level steps for the KNN algorithm can be described as:
- Decide on the value of k: k is a hyperparameter. which is picked by the user. This will be discussed more below.
- Calculate the distance between each training data point and the input data point
- Sort the distances of the training examples to the input data point. The training data that are closest to the new data will go to the top of the list
- Select the k data points that are closest to the input data point
- Use the labels from the k-nearest neighbours to predict the label of the new data point 

The main steps listed above are shown in the diagram below [1]:

<p align="center">
<img src="https://user-images.githubusercontent.com/11619696/233284237-6bc5d015-9fc3-4a36-a0d9-69d2057082a4.png" />
</p>



## Distances
The goal of KNN is to determine the group of neighbours, to do this, the algorithm needs to determine distances. The process starts with a query point. The distance from a query point to its neighbours is determined. The distance is calculated using one of several possible distance measurement options. A popular one would be the Euclidean distance method, which uses the following equation:

```math
d(x,y) = \sqrt{\sum_{i=1}^{k} (x_i - y_i)^2}
```

The Euclidean distance is represented in the image below:
<p align="center">
<img src="https://user-images.githubusercontent.com/11619696/233567036-1f831abf-1ae4-4ee5-be7e-65d5c7cc86a5.png" />
</p>

The image shows that the Euclidean distance is simply the measure of the straight line between two points (i.e. the new data point and the training data). 

Other methods include Manhattan, Minkowski, and Hamming distances. 

When looking at the Euclidean distance method, the distance between the chosen query point and the surrounding data points is calculated, and it is these distances that are used to form what are called decision boundaries. The decision boundaries are what separate the data points into various regions. 

## What is the k?
In the most simple terms, the `k` value in KNN is the number of neighbours we are interested in finding, for a given data point. If we select `k=1`, all points in the dataset will be assigned to a single class. Selecting `k=2` will split the dataset into two groups, and so on.

One must be careful when setting a value for `k`, as wrong values can lead to overfitting or underfitting. However, the figure picked for `k` will depend on the data, however, some suggest that odd numbers of `k` are recommended to avoid coupling within the data. 

The KNN algorithm has several advantages. First, it is called a "lazy" learning algorithm, meaning it does not require any training data to build a model, instead, as discussed, it stores all that training data, and uses that to make predictions. This means that KNN can be useful for smaller datasets. 

## Algorithm Pseudocode
Below is the pseudocode for the KNN algorithm [3]:
1. Calculate $d(x,y)$ for `y=1,2,..., n`
2. Arrange the calculated `n` distances in a non-decreasing order
3. Choose a positive integer for `k`, and take the first `k` distance
4. Find the `k`-points corresponding to the `k`-distances
5. Let `k_y` denote the number of elements which are members of the `y^th` class
6. If $k_y > k_j \forall k \neq j$

# Sources
[1] IBM, "What is the k-nearest neighbours algorithm?," [Online]. Available: https://www.ibm.com/uk-en/topics/knn. [Accessed 12 2 2023].      
[2] C. Albon, Machine Learning with Python Cookbook, O'Reilly Media, Inc., 2018.  
[3] R. Saxena, "Dataaspirant," 23 12 2016. [Online]. Available: https://dataaspirant.com/k-nearest-neighbor-classifier-intro/. [Accessed 21 4 2023].     

[x] https://sebastianraschka.com/pdf/lecture-notes/stat479fs18/02_knn_notes.pdf 
