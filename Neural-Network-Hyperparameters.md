# Introduction
This section of the wiki will present information on the various hyperparameters which can be tuned when working with neural networks. 

# Optimisers
This section will give a brief overview of the various optimisers investigated during this project.

### Stochastic Gradient Descent (SGD)
Before getting into SGD, we will quickly review gradient descent. The gradient descent optimiser tries to minimise a model's `cost function` by moving in the direction of the negative gradient. Doing so allows the system to converge on an optimal set of parameters that best fits the data `[1]`. 

The cost function is used to estimate how badly a model is performing. At its heart, the `cost function` calculates the difference between the predicted and actual output from the training data. These differences are then summarised into a single value. Minimising the cost function minimises the differences between the expected and calculated values. The `cost function` is minimised through iterative processing of changing the algorithm's weights via backpropagation. 

The idea of gradient descent is maybe best to understand with the following image:
<p align="center">
<img src = "https://github.com/ofithcheallaigh/masters_project/assets/11619696/9ad03947-4300-4691-af1c-3b52e782e847" />
</p>

The point where the gradient descent algorithm converges is the point at which further modification to the parameters provides little to no worthwhile changes to the loss figure. This is because when the algorithm has converged, the model has optimised weights `[2]`.

Calculating gradients on large datasets can be expensive, so gradient descent is not well-suited for this type of work. This is where stochastic gradient descent comes in. The word `stochastic` means that the system has an element of randomness, which the algorithm is based on [3]. The SGD algorithm will use random subsets of data to work out the algorithm parameters. This means that each update is done on "new" data (i.e. data the algorithm has not previously seen). This means SGD will require more iterations than gradient descent to find the local or global minima. The increased number of iterations means the computation time will be increased. Still, even with this increase in computational time, the overall computational cost is less when compared to gradient descent `[3]` because SGD is much faster than gradient descent in carrying out its calculations because it is doing those calculations on a much smaller subset of the data.

It is worth keeping in mind that the random nature of SGD means that there is the potential for the algorithm updates to be "noisy", and this noise can mean that it does not converge to the exact global minimum, meaning that DGS can be less accurate than gradient descent [4]. As with most things with neural networks, these have to be considered, and the best decision made for the application. 

### RMSProp
RMSProp stands for Root Mean Square propagation. RMSProp maintains a running average of the squared gradients of mini-batches. This allows RMSprop to converge faster than the original optimiser (RProp) [5]. RMSProp is an extension of gradient descent and the AdaGrad version of gradient descent. It uses a decaying average of partial gradients, allowing the algorithm to "forget" earlier gradients of focus on the most recent gradients observed during the search phase, overcoming shortfalls seen in other algorithms [6].

RMSProp is relatively easy to implement and can be used on a range of neural network architectures; however, it can be computationally expensive and 


### Adam
Adam is short for Adaptive Moment Estimation and is an adaptive learning rate optimiser algorithm designed to work with deep learning networks. The optimiser dates back to 2014, so it is a standard tool in the designer's toolbox. Adam uses the power of adaptive learning rates to allow it to determine individual learning rates. This approach differs from SGD, which holds a single rate throughout. 

Adam combines elements from SGD and RMSProp to make a computationally efficient algorithm that requires only little memory. In addition, Adam was designed to work well with very noisy datasets with sparse gradients [7].

# Batch Size
The `batch size` is the hyperparameter that controls the number of samples the system processes at a time before updating the model's internal parameters [8]. Batch size can have an impact on the overall accuracy of the model. While there is no one-size-fits-all solution for which batch size to use, there are a number of things to keep in mind:
- A larger batch size will generally result in a fast convergence
- A smaller batch size will require less memory and computation but may take longer to converge 
- A larger batch size can be used as a form of filtering, in that any noise present in a larger batch should be averaged out
- A larger batch size can help with stability in neural networks because a larger batch size is less affected by outliers in the data

The best batch size will depend on the neural network's architecture, the available resources and the data used to train the system, and ultimately is a balance between the desired convergence speed, the desire for stability, the acceptable tolerance to noise and the number of resources available to the network.

# References
[1] Analytics Vidhya, "How Does the Gradient Descent Algorithm Work in Machine Learning?", 2 10 2020. [Online]. Available: https://www.analyticsvidhya.com/blog/2020/10/how-does-the-gradient-descent-algorithm-work-in-machine-learning/. [Accessed 2023 5 10].
[2] C. Msck, "Machine learning fundamentals (I): Cost functions and gradient descent," 27 11 2017. [Online]. Available: https://towardsdatascience.com/machine-learning-fundamentals-via-linear-regression-41a5d11f5220. [Accessed 10 5 23]
[3] A. Gupta, "A comprehensive guide on deep learning optimisers," 7 10 2021. [Online]. Available: https://www.analyticsvidhya.com/blog/2021/10/a-comprehensive-guide-on-deep-learning-optimizers/. [Accessed 10 5 2023].     
[4] R. Roy, "ML | Stochastic Gradient Descent (SGD)," 1 3 2023. [Online]. Available: https://www.geeksforgeeks.org/ml-stochastic-gradient-descent-sgd/. [Accessed 11 5 2023].         
[5] J. Huang, "RMSProp," 25 8 2022. [Online]. Available: https://optimization.cbe.cornell.edu/index.php?title=RMSProp#. [Accessed 11 5 2023].      
[6] J. Brownlee, "Gradient Descent With RMSProp from Scratch," 21 5 2021. [Online]. Available: https://machinelearningmastery.com/gradient-descent-with-rmsprop-from-scratch/. [Accessed 1 5 2023].       
[7] T. Aremu, "Impact of Optimizers in Image Classifiers," Medium, 22 8 2022. [Online]. Available: https://pub.towardsai.net/impact-of-optimizers-in-image-classifiers-3b04ed20823a. [Accessed 29 4 2023].     
[8] D. Devansh, "How does Batch Size impact your model learning," 22 1 2022. [Online]. Available: https://medium.com/geekculture/how-does-batch-size-impact-your-model-learning-2dd34d9fb1fa. [Accessed 7 5 2023].