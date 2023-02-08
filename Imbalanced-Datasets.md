# Introduction
The issue of imbalanced datasets came up in the project when I started to look at processing data to train a model with a view to determining if a particular grid had an object or not. 

The way the data was collected meant that the dataset with an object in place would contain 9 grids, each with data for an object, and while a dataset for no-object in place would also contain data from 9 grids. This is fine when the whole dataset is being processed, as is the case for a straight binary classification of "Is there an object in place or not". However, the issue gets more complicated as we start to look at doing a grid-by-grid analysis. 

So, let's take a slight step back, before moving forward. If we say, for example, that a full dataset gathered when an object was in place contains information for 9 grids, has in total 9000 samples, with each grid containing 1000 samples. That is 1000 samples for Grid 1, 1000 samples for Grid 2 and so on. We also have another dataset with samples from when no object was in place. Again, there are 9000 samples, gathered across 9 grids, again, with 1000 samples per-grid. 

In the initial "is there an object there" analysis, I applied the whole of the two dataset, because the 'response' variable was either a 'yes' or a 'no'. So in that situation, 9000 samples were being processed for each dataset. But in a grid-by-grid approach, we are looking to model if an object is present in Grid x or not. For this, the grid number becomes the 'response'. We therefore cannot have two datasets with the same grid numbers (i.e. 1 to 9). So, we change the grid number for the "no object" to 0.

Now, if we feed both dataset into the algorithm, and if we take Grid 1 as an example, we not have 1000 samples from Grid 1 being modelled against 9000 samples for Grid 0. This means that the Grid 0 data becomes the majority, or dominant dataset, and therefore creates an imbalance. 


# Whys is this a problem?
According to the Google Developers Foundational Course on Machine learning [1], there are three degrees of imbalance: mild, moderate and extreme. They break the degree of imbalance down as follows:

| Degree of Imbalance | Size of Minority Class |
|---------------------|------------------------|
| Mild | 20% to 40% of the dataset |
| Moderate | 1% to 2% of the dataset |
| Extreme | <1% of the dataset | 

The above table tells us that working with any imbalanced dataset is an issue, but the impact that issue could have varies depending on amount of imbalance. This is because classification models in ML are generally built on the assumption that there will be an an equal number of data points for each class [2]. If a dataset is imbalanced, the model will spend most of the time being trained on the majority data. 

There are a number of things that can be done when dealing with imbalanced datasets, such as:
1. Try to train in the true distribution of the dataset
2. The majority dataset can be down-sampled



# Sources
[1] “Imbalanced Data.” Machine Learning . Jul. 18, 2022. https://developers.google.com/machine-learning/data-prep/construct/sampling-splitting/imbalanced-data (accessed: Feb. 08, 2022).

[2] J. Brownlee. "A Gentle Introduction to Imbalanced Classification - MachineLearningMastery.com." MachineLearningMastery.com. https://machinelearningmastery.com/what-is-imbalanced-classification/ (accessed Feb. 8, 2023).