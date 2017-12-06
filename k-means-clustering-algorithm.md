### KMeans：
k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.


![](http://images.cnitblog.com/blog/573996/201311/15181731-98365db866bf44ddb7cfafc924cfebbf.png)

![](http://images.cnitblog.com/blog/573996/201311/15181915-a7d18dcde0464a5685ed9508f5d88ed7.png)

![](http://images.cnitblog.com/blog/573996/201311/15181938-4c160d22e8034ce0a57e455a551e4c29.png)

![](http://images.cnitblog.com/blog/573996/201311/15181807-bdd3782c84f249c5bef85378d372d3cd.png)


```ruby
Compare K-means and GMM:
KMeans：
1. Objective function：§Minimize the TSD
2. Can be optimized by an EM algorithm.
          §E-step: assign points to clusters.
          §M-step: optimize clusters.
          §Performs hard assignment during E-step.
3. Assumes spherical clusters with equal probability of a cluster.


GMM：
1. Objective function：§Maximize the log-likelihood.
2. EM algorithm：
          §E-step: Compute posterior probability of membership.
          §M-step: Optimize parameters.
          §Perform soft assignment during E-step.
3. Can be used for non-sphericalclusters. Can generate clusterswith different probabilities.

```