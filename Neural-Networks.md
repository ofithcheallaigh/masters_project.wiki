# Introduction
This section aims to detail how neural networks operate within the world of deep learning.

# Understanding Neural Networks
Neural networks were proposed by Warren McCulloch and Walter Pitts in 1944. McCullough, a neurophysiologist, and Pitts, a logician, both worked at the University of Chicago. And it was from there, in 1943 both men authored a paper called _A Logical Calculus of the Ideas Imminent in Nervous Activity_ [1].  This paper introduced an idea that is considered to be the first step on the path to the perceptron: the McCulloch-Pitts neuron [2]. This paper presented a simplified model, using propositional logic, of how biological neurons might work in an animals brain to complete complex tasks. This is the first artificial neural network (ANN) architecture. 

These early succession led to the ideal that before long humans would be interacting with intelligent machines, just like The Jetsons [3].


<p align="center">
    <img src="https://user-images.githubusercontent.com/11619696/226144237-fc6106ea-e9cf-4fbf-bc34-3bbabd4ec283.png" width="700" height="400"/>
</p>

But this was not to be, and artificial intelligence entered what is call the AI winter which lasted from the late 1970s to the early 1990s. Of course, not all worked ended, but, with a few exceptions, there were not that many advancements. 

In the most simple terms, neural networks are networks of neurons that we can use to make predictions, based on a good training data set, or make classifications, again, based on a good data set. A high level view of a neural network which contains an input layer, an output later and two hidden layers, shown below.   

<p align="center">
    <img src="https://user-images.githubusercontent.com/11619696/226205033-0ff66514-1e63-48e8-9bdd-52805477bee5.png" />
</p>

The final layer, the output layer is the prediction layer. The arrows show how each layer is connected and also indicates the direction of travel of the data through the model [4].

A perfectly reasonable question to ask at the start of trying to understand neural networks is: what is a neural network actually trying to do? To try and answer this question, we will scale back our model shown above to the following:

<p align="center">
    <img src="https://user-images.githubusercontent.com/11619696/226207318-16e0d22e-8fef-4ae0-8198-253851a63510.png" />
</p>

This is a simple logistic regression, with one variable ($x$). The activation in the above system will be the `sigmoud` function, and the system above can be rewritten as the following equation:

$$\text{sigmoid}(w1 \times X + B_{0}) = \text{Predicted Probability}$$

In this system $X$ is the input, for a single feature that we give to the model so it can calculate a prediction. $w1$ is the estimated slope parameter of the logistic regression/ The $B_{0}$ parameter is the bias, which can be thought of as the intercept term for regression. The main idea here is that in a neural network, each neuron in the system has its own bias term. As stated above, each neuron will have a `sigmoud` activation function, which is the function which gives a probability as the output. The $w1 \times X + B_{0}$ equation is applied to the `sigmoud` function which generates the probability output.     

From this, we can start to see that weight, biases and the activation function are critical parts of a deep learning network. Complex neural networks can have multiple hidden layers, but the principle described above remains the same. The only difference in a larger model is that the number of weights, biases and activation functions increases. A larger system will be investigated further below.

Let us look at a situation where 1 input is fed into 2 neurons with a `sigmoid` activation function. This is shown in the image below:

<p align="center">
    <img src="https://user-images.githubusercontent.com/11619696/226215612-a05f08f8-dc91-4d3c-a77e-17b8375a94f5.png" />
</p>

The notation $W_{1,1}$ indicates a weight that lives in the connection between `input1` and `Neuron1`, and $W_{1,2}$ denotes an connection that lives between `input1` and `Neuron2` [4].




# References
[1] http://www.cse.chalmers.se/~coquand/AUTOMATA/mcp.pdf     
[2] https://www.historyofinformation.com/detail.php?entryid=782    
[3] https://screenrant.com/times-the-jetsons-predicted-the-future/#14-robot-servants     
[4] https://towardsdatascience.com/understanding-neural-networks-19020b758230     
[x] https://towardsdatascience.com/mcculloch-pitts-model-5fdf65ac5dd1    