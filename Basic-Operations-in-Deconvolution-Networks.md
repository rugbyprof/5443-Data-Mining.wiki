## Unpooling: 
In the convnet, the max pooling operation is non-invertible, however we can obtain an approximate inverse by recording the locations of the maxima within each pooling region in a set of switch variables. In the de conv net, the Unpooling operation uses these switches to place the reconstructions from the layer above into appropriate locations, preserving the structure of the stimulus.

## Rectification:
The convnet uses relu non-linearities, which rectify the feature maps thus ensuring the feature maps are always positive. To obtain valid feature reconstructions at each layer (which also should be positive), we pass the reconstructed signal through a relu non-linearity.

## Filtering:
The convnet uses learned filters to convolve the feature maps from the previous layer. To invert this, the de conv net uses transposed versions of the same filters, but applied to the rectified maps, not the output of the layer beneath. In practice this means flipping each filter vertically and horizontally.

![](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=imgres&cd=&cad=rja&uact=8&ved=0ahUKEwje7bjSitvXAhUFm-AKHf9-CCAQjRwIBw&url=https%3A%2F%2Fwww.quora.com%2FHow-do-I-visualize-high-level-feature-in-a-deep-convolutional-neural-network&psig=AOvVaw0rgllE7UIq3dJB3snugnum&ust=1511745945406918)