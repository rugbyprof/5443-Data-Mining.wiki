This algorithm assumes apriori that there are 'n' Gaussian and then algorithm try to fits the data into the 'n' Gaussian by expecting the classes of all data point and then maximizing the maximum likelihood of Gaussian centers.

**Algorithmic steps for Expectation Maximization(EM) clustering **

Let  X = {x1, x2, x3, ..., xn} be the set of data points

V = {µ1, µ 2, µ 3, ..., µc} be the set of means of Gaussian

P = {p1, p2, p3, …, pc} be the set of probability of occurrence of  each Gaussian

1) On the ith iteration initialize:

![](https://sites.google.com/site/dataclusteringalgorithms/_/rsrc/1273052350694/gaussian-clustering-algorithm/EM1.JPG?height=20&width=400)

2) Compute the “expected” classes of all data points for each class using:

![](https://sites.google.com/site/dataclusteringalgorithms/_/rsrc/1273052431531/gaussian-clustering-algorithm/EM2.JPG?height=61&width=400)

3) Compute “maximum likelihood µ” given our data class membership distribution using:

![](https://sites.google.com/site/dataclusteringalgorithms/_/rsrc/1273052549185/gaussian-clustering-algorithm/EM3.JPG?height=83&width=200)
![](https://sites.google.com/site/dataclusteringalgorithms/_/rsrc/1273052581196/gaussian-clustering-algorithm/EM4.JPG?height=67&width=200)

where,‘R’ is the number of   data points.

![](https://sites.google.com/site/dataclusteringalgorithms/_/rsrc/1273874885944/gaussian-clustering-algorithm/EM.jpg)

Fig I: Showing the result of Gaussian(EM) algorithm for data set of size 'N' = 60

```ruby
Advantage
1) Gives extremely useful result for the real world data set.

Disadvantage
1) Algorithm is highly complex in nature.

```