## What are Deconvolutional networks?
Deconvolutional networks (De Conv Nets) have been proposed to visualize image patterns that strongly activate any given neuron in a Convolutional Neural Networks and therefore shed some light on the Convolutional Neural Networks structure. However, the De Conv Net construction is partially heuristic and so are the corresponding visualizations.

Reference: https://www.robots.ox.ac.uk/~vedaldi/assets/pubs/mahendran16salient.pdf 

## What is Unpooling? 
In the convnet, the max pooling operation is non-invertible, however we can obtain an approximate inverse by recording the locations of the maxima within each pooling region in a set of switch variables. In the de conv net, the Unpooling operation uses these switches to place the reconstructions from the layer above into appropriate locations, preserving the structure of the stimulus.

## What is Rectification?
The convnet uses relu non-linearities, which rectify the feature maps thus ensuring the feature maps are always positive. To obtain valid feature reconstructions at each layer (which also should be positive), we pass the reconstructed signal through a relu non-linearity.

## What is Filtering?
The convnet uses learned filters to convolve the feature maps from the previous layer. To invert this, the de conv net uses transposed versions of the same filters, but applied to the rectified maps, not the output of the layer beneath. In practice this means flipping each filter vertically and horizontally.

## What is Max Pooling?
Max pooling is a sample-based discretization process. The objective is to down-sample an input representation (image, hidden-layer output matrix, etc.), reducing its dimensionality and allowing for assumptions to be made about features contained in the sub-regions binned.

Reference: https://www.quora.com/What-is-max-pooling-in-convolutional-neural-networks


## What is a Dropout?
Dropout is a regularization technique for reducing overfitting in neural networks by preventing complex co-adaptations on training data. It is a very efficient way of performing model averaging with neural networks. The term "dropout" refers to dropping out units (both hidden and visible) in a neural network.

Reference: https://en.wikipedia.org/wiki/Dropout_(neural_networks)

## What is a epoch?
o	Measure of the number of times all of the training vectors are used once to update the weights.
o	For batch training, all of the training samples pass through the learning algorithm simultaneously in one epoch before weights are updated.
o	For sequential training, all of the weights are updated after each training vector is sequentially passed through the training algorithm.

Reference: http://www.ritchieng.com/machine-learning/deep-learning/tensorflow/deep-neural-nets/ 
