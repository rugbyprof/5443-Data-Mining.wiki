### The Algorithm
Fuzzy c-means (FCM) is a method of clustering which allows one piece of data to belong to two or more clusters. This method (developed by Dunn in 1973 and improved by Bezdek in 1981) is frequently used in pattern recognition. It is based on minimization of the following objective function:

![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image019.gif)![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image021.gif)

where m is any real number greater than 1, uij is the degree of membership of xi in the cluster j, xi is the ith of d-dimensional measured data, cj is the d-dimension center of the cluster, and ||*|| is any norm expressing the similarity between any measured data and the center.
Fuzzy partitioning is carried out through an iterative optimization of the objective function shown above, with the update of membership uij and the cluster centers cj by:

![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image023.gif)![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image025.gif)

### Example

To better understand this principle, a classic example of mono-dimensional data is given below on an x axis.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/71/Fuzzy_Example_1.jpg/342px-Fuzzy_Example_1.jpg)

This data set can be traditionally grouped into two clusters. By selecting a threshold on the x-axis, the data is separated into two clusters. The resulting clusters are labelled 'A' and 'B', as seen in the following image. Each point belonging to the data set would therefore have a membership coefficient of 1 or 0. This membership coefficient of each corresponding data point is represented by the inclusion of the y-axis.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Example_2.jpg/363px-Example_2.jpg)

In fuzzy clustering, each data point can have membership to multiple clusters. By relaxing the definition of membership coefficients from strictly 1 or 0, these values can range from any value from 1 to 0. The following image shows the data set from the previous clustering, but now fuzzy c-means clustering is applied. First, a new threshold value defining two clusters may be generated. Next, new membership coefficients for each data point are generated based on clusters centroids, as well as distance from each cluster centroid.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/ce/Example_3.jpg/375px-Example_3.jpg)

As one can see, the middle data point belongs to cluster A and cluster B. the value of 0.3 is this data point's membership coefficient for cluster A
