# Introduction
This section of the wiki will present information on the various hyperparameters which can be tuned when working with neural networks. 

# Optimisers
This section will detail the various optimisers used during this project. The optimisers were used during the investigation of tuning the neural network parameters. 

## Stochastic Gradient Descent (SGD)
Before getting into SGD, we will quickly review gradient descent. The gradient descent optimiser tries to minimise a model's `cost function` by moving in the direction of the negative gradient. Doing so allows the system to converge on an optimal set of parameters that best fits the data `[1]`. 

The cost function is used to estimate how badly a model is performing. At its heart, the `cost function` calculates the difference between the predicted and actual output from the training data. These differences are then summarised into a single value. Minimising the cost function minimises the differences between the predicted value and the calculated value. The `cost function` is minimised through iterative processing of changing the algorithm's weights via backpropagation. 

The idea of gradient descent is maybe best to understand with the following image:
<p align="center">
<img src = "https://github.com/ofithcheallaigh/masters_project/assets/11619696/9ad03947-4300-4691-af1c-3b52e782e847" />
</p>

The point where the gradient descent algorithm converges is the point at which any further modification to the parameters provides little to no worthwhile changes to the loss figure. When the algorithm has converged, the model has optimised weights [2].

Calculating gradients on large datasets can be expensive, which is why gradient descent is not well-suited for this type of work. This is where stochastic gradient descent comes in. The word `stochastic` mean that the system has an element of randomness, and this is what the algorith is based on [3].

## Adam
Adam is short for Adaptive Moment Estimation and is an adaptive learning rate optimiser algorithm designed to work with deep learning networks. The optimiser dates back to 2014, so it is a standard tool in the designer's toolbox. Adam uses the power of adaptive learning rates to allow it to determine individual learning rates. 

# References
[1] Analytics Vidhya, "How Does the Gradient Descent Algorithm Work in Machine Learning?", 2 10 2020. [Online]. Available: https://www.analyticsvidhya.com/blog/2020/10/how-does-the-gradient-descent-algorithm-work-in-machine-learning/. [Accessed 2023 5 10].
[2] C. Msck, "Machine learning fundamentals (I): Cost functions and gradient descent," 27 11 2017. [Online]. Available: https://towardsdatascience.com/machine-learning-fundamentals-via-linear-regression-41a5d11f5220. [Accessed 10 5 23]
[3] A. Gupta, "A comprehensive guide on deep learning optimizers," 7 10 2021. [Online]. Available: https://www.analyticsvidhya.com/blog/2021/10/a-comprehensive-guide-on-deep-learning-optimizers/. [Accessed 10 5 2023].