# Introduction
This section of the wiki will present information on the various hyperparameters which can be tuned when working with neural networks. 

# Optimisers
This section will detail the various optimisers used during this project. The optimisers were used during the investigation of tuning the neural network parameters. 

## Stochastic Gradient Descent (SGD)
Before getting into SGD, we will quickly review gradient descent. The gradient descent optimiser tries to minimise a model's `cost function` by moving in the direction of the negative gradient. Doing so allows the system to converge on an optimal set of parameters that best fits the data `[1]`. 

The cost function is used to estimate how badly a model is performing. At its heart, the `cost function` calculates the difference between the predicted and actual output from the training data. These differences are then summarised into a single value. Minimising the cost function minimises the differences between the expected and calculated values. The `cost function` is minimised through iterative processing of changing the algorithm's weights via backpropagation. 

The idea of gradient descent is maybe best to understand with the following image:
<p align="center">
<img src = "https://github.com/ofithcheallaigh/masters_project/assets/11619696/9ad03947-4300-4691-af1c-3b52e782e847" />
</p>

The point where the gradient descent algorithm converges is the point at which further modification to the parameters provides little to no worthwhile changes to the loss figure. This is because when the algorithm has converged, the model has optimised weights [2].

Calculating gradients on large datasets can be expensive, so gradient descent is not well-suited for this type of work. This is where stochastic gradient descent comes in. The word `stochastic` means that the system has an element of randomness, which is what the algorithm is based on [3]. The SGD algorithm will use random subsets of data to work out the algorithm parameters. This means that each update is done on "new" data (i.e. data the algorithm has not previously seen). This means that SGD will require more iterations than gradient descent to find the local or global minima. The increased number of iterations means the computation time will be increased, but even with this increase in computational time, the overall computational cost is less when compared to gradient descent [3] because SGD is much faster than gradient descent in carrying out its calculations, because it is doing those calculations on a much smaller subset of the data.

It is worth keeping in mind that the random nature of SGD means that there is the potential for the algorithm updates to be "noisy", and this noise can mean that it does not converge to the exact global minimum, meaning that DGS can be less accurate than gradient descent [4]. 

As with most things with neural networks, these considered have to be taken into account and the best decision made for the application. 


## Adam
Adam is short for Adaptive Moment Estimation and is an adaptive learning rate optimiser algorithm designed to work with deep learning networks. The optimiser dates back to 2014, so it is a standard tool in the designer's toolbox. Adam uses the power of adaptive learning rates to allow it to determine individual learning rates. This approach is different to SGD for example, which holds a single rate throughout. 

https://towardsdatascience.com/adam-latest-trends-in-deep-learning-optimization-6be9a291375c#:~:text=Adam%20can%20be%20looked%20at,itself%20like%20SGD%20with%20momentum.      

# References
[1] Analytics Vidhya, "How Does the Gradient Descent Algorithm Work in Machine Learning?", 2 10 2020. [Online]. Available: https://www.analyticsvidhya.com/blog/2020/10/how-does-the-gradient-descent-algorithm-work-in-machine-learning/. [Accessed 2023 5 10].
[2] C. Msck, "Machine learning fundamentals (I): Cost functions and gradient descent," 27 11 2017. [Online]. Available: https://towardsdatascience.com/machine-learning-fundamentals-via-linear-regression-41a5d11f5220. [Accessed 10 5 23]
[3] A. Gupta, "A comprehensive guide on deep learning optimisers," 7 10 2021. [Online]. Available: https://www.analyticsvidhya.com/blog/2021/10/a-comprehensive-guide-on-deep-learning-optimizers/. [Accessed 10 5 2023].     
[4] R. Roy, "ML | Stochastic Gradient Descent (SGD)," 1 3 2023. [Online]. Available: https://www.geeksforgeeks.org/ml-stochastic-gradient-descent-sgd/. [Accessed 11 5 2023].      