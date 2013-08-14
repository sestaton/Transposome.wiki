The Louvain clustering method is very efficient in time, though the algorithm results in over-clustering and this problem has been noted elsewhere. The solution is to find union in the graph for two communities given a certain degree of intersection. Formally,

![equation](http://latex.codecogs.com/gif.latex?A%20%5Cbigcup%20B%20%5Cleft%5C%7B%5Cbegin%7Bmatrix%7D%20if%20A%20%5Cbigcap%20B%20%3E%20i%20%5C%5C%20otherwise%20%28A%2C%20B%29%20%5Cend%7Bmatrix%7D%5Cright.)

where *i* is chosen as a percent of intersection of sets *A* and *B*. Finding the intersection of these sets is accomplished by finding split paired-end reads (described below).

**ALGORITHM DESCRIPTION**

Using short insert paired-end reads...