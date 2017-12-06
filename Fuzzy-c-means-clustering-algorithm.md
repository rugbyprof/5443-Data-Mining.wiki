### The Algorithm
Fuzzy c-means (FCM) is a method of clustering which allows one piece of data to belong to two or more clusters. This method (developed by Dunn in 1973 and improved by Bezdek in 1981) is frequently used in pattern recognition. It is based on minimization of the following objective function:

![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image019.gif)![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image021.gif)

where m is any real number greater than 1, uij is the degree of membership of xi in the cluster j, xi is the ith of d-dimensional measured data, cj is the d-dimension center of the cluster, and ||*|| is any norm expressing the similarity between any measured data and the center.
Fuzzy partitioning is carried out through an iterative optimization of the objective function shown above, with the update of membership uij and the cluster centers cj by:

![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image023.gif)![](https://home.deib.polimi.it/matteucc/Clustering/tutorial_html/images/image025.gif)
