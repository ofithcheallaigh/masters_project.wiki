# Activation Functions
The activation function is one of the most important parts a to the deep learning model. It is what will determine the output of a model, the model's accuracy as well as how computationally efficient it is [1].   

The simplest activation function is a linear activation function. A linear activation function is one where no transform is applied to the input. This type of system is very easy to train, but it cannot learn complex systems. Linear activation functions will commonly be found in the output layer for networks that will predict a quantity, for example, in regression problems [4]. For this reason, non-linear activation functions are preferred, because they allow nodes to learn more complex features in the input data. Two common non-linear activation functions are the `sigmoid` function and the `hyperbolic tangent (tanh)` function, and well as the `relu` activation function. More on these later.

Another important parameter is the activation function. What is the purpose of interaction functions? Activation functions will impact two things:
1. Interaction effects
2. Non-linear effects     

An interaction effect is where one variable, `var1`, affects a prediction which depends on another variable, `var2`. As an example, let's look at hypertension. An indicator of hypertension is a person's body weight. But someone may have a body weight which, alone would make a person think they are likely to have hypertension, but they could be relatively tall, in which case, their body weight would be normal. So in reality, a person's height also has an impact on their risk of hypertension, so we would have to say weight and height impact a risk of hypertension.

Non-linearities can be seen if one plotted their prediction on one axis and a variable

The `sigmoid` function is probably one of the best-known activation functions, and can be seen in the plot below:

<p align="center">
 <img src="https://user-images.githubusercontent.com/11619696/224849328-3089160e-798c-4062-b82a-ba6ba10419f6.png" />
</p>


The `sigmoid` function is a mathematical function which has an 'S'-shaped curve, which is also known as the sigmoid curve. The sigmoid function is monotonic, meaning that it is either entirely non-increasing or non-decreasing. A monotonic function's first derivative will not change sign [2]. Another characteristic of the `sigmoid` function is that it is constrained by a pair of horizontal asymptotes as $x \rightarrow \infty$. The equation for the `sigmoid` function is:

$$s(x) = \frac{1}{1+e^x}$$

The `sigmoid` function is good to use in models where one needs a probability as the output since probabilities exist between 0 and 1. There is a version of the `sigmoid` function called the `softmax` function, which is an activation function used in multi-class classification systems. The `softmax` activation function is, again, a mathematical function that transforms a vector of numbers (int, float etc.) into a vector of probabilities. This probability of each value is representative of the relative size of the values in the vector [3]. The `softmax` activation function is best used in the output layer of a neural network that predicts a multinomial probability. It can be used on hidden layers, but that is less common. The `softmax` activation will output one value for each of node in the output layer. When carrying out a multi-class analysis, the target or response variable which holds the class labels must be encoded. In other words, if they are not already, they must be converted to an integer representing each class from 0 to N-1, where N is the number of classes. If there is categorical data, this needs to be One Hot Encoded.

The `tanh` activation function is similar to the `sigmoid` function, but can offer better performance. The range of the `tanh` function is from $(-1\  \text{to} \ 1)$. The `tanh` function (shown below) is a similar shape to the `sigmoid` function. 

<p align="center">
    <img src="https://user-images.githubusercontent.com/11619696/227354535-2b58c412-5c7c-44cb-9bb5-ebad322e2e8c.png" />
</p>    

The advantage of this type of function is that the inputs will be mapped better. For example, a negative input will be mapped strongly negative, inputs near the zero range will be mapped near the zero, and positive inputs mapped more strongly in line with the positive portion of the `tanh` graph.

Another activation function is the `relu` function, often stylised to ReLU. This stands for Rectified Linear Unit, which is a linear function. The `relu` function is defined as:

$$f(x) =
                                     \begin{cases}
                                       x, & \text{if}\ x>1 \\
                                       1, & \text{otherwise}
                                     \end{cases} \\ $$

$$f^{'}(x) = 
\begin{cases}
1, & \text{if}\ x>0 \\
0, & \text{if} x<0
                                     \end{cases}$$

where $x$ is the input to the neuron. 
This type of function is also known as a ramp function, and for the electronics engineers out there, it can be thought of as similar to a half-wave rectifier. In very simple terms, we can say the `relu` activation function is 0 for all negative inputs, but the output equals the input for all positive inputs. This is shown in the figure below:

<p align="center">
 <img src="https://user-images.githubusercontent.com/11619696/226066070-76f2f9b2-a98b-4476-9757-37dc2d623cb7.png"     
     width="400" 
     height="400"/>
</p>

The `relu` function is very efficient in terms of computing, and it does not suffer from the vanishing gradient point problem (where gradients will be so small, it prevents the weights from being updated), because the outputs will always be 1 for positive inputs and 0 for negative inputs. However, a `relu` function can die. A dying `relu` comes about in a situation where a lot of `relu` neurons only output values of 0. From the diagram above, we can see that this can happen when the inputs are in the negative range. When the input range is negative, the outputs are 0. When this happens, the gradients are not changing, and as a result, the weights are not updated [4].


# Sources
[1] https://towardsdatascience.com/why-rectified-linear-unit-relu-in-deep-learning-and-the-best-practice-to-use-it-with-tensorflow-e9880933b7ef     
[2] https://mathworld.wolfram.com/MonotonicFunction.html      
[3] https://machinelearningmastery.com/softmax-activation-function-with-python/      
[4] K. Leung, "The Dying ReLU Problem, Clearly Explained," Medium, 30 3 2021. [Online]. Available: https://towardsdatascience.com/the-dying-relu-problem-clearly-explained-42d0c54e0d24. [Accessed 11 5 2023].     