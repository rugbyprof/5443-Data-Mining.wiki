Rectified Linear Unit is a non-linear operation. It’s math is also very simple—wherever a negative number occurs, swap it out for a 0.  The rectifier function is an activation function f(x) = Max(0, x) . This helps the CNN stay mathematically healthy by keeping learned values from getting stuck near 0 or blowing up toward infinity. It’s the axle grease of CNNs—not particularly glamorous, but without it they don’t get very far. This function is used instead of a linear activation function to add non linearity to the network. This is used because it can be computed efficiently compared to more conventional activation functions like the sigmoid and hyperbolic tangent.  

it's one of the activation function in Neural Networks

![](http://brohrer.github.io/images/cnn10.png)

<sup>**References:**</sup><br>
<sup>Source: https://github.com/Kulbear/deep-learning-nano-foundation/wiki/ReLU-and-Softmax-Activation-Functions#rectified-linear-units</sup>
<br><sup>Source: http://brohrer.github.io/how_convolutional_neural_networks_work.html</sup>