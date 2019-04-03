# Welcome 

# HPC-Workshop wiki!

## Day 1 - intro to Spark
 * RDD - Resilient Distributed Dataset

[Bridges Info](https://www.psc.edu/bridges/user-guide)

[Info Regarding WorkShop](https://www.psc.edu/current-workshop)

[Can be found on youtube](https://www.youtube.com/XSEDETraining)

[Spark || pyspark RDD](spark.apache.org/docs/latest/api/python/pyspark.html#pyspark.RDD)

 * Pair RDD : Key value Operations
 * Can use the techniques we use in pandas but in spark we use rdd
 * rdd.reduceByKey(lambda x,y: x+y) : automatically takes values x,y of same key(eg: "the" in a map "(('the',1),('the',1))" adds 1+1 to key and reduce it to ('the',2)) and adds them, making them a value of key.
 * data scientists always use keys to handle data instead of values, so they flip the data.
 * Mlib - Sparks Toolset for a lot of classic machine learning algorithms.

**Excercise 1**

If you are starting from scratch on the login node: 
1) interact  
2) cd BigData/Shakespeare  
3) module load spark  
4) pyspark 

Let’s try a few simple exercises.
1) Count the number of lines
2) Count the number of words (hint: Python "split" is a workhorse)
3) Count unique words
4) Count the occurrence of each word
5) Show the top 5 most frequent words


**For solution check simpleExcersice.py**

**Exercise 2**

* Clustering 
* Used Kmeans Clustering to cluster 5000 datapoints.
* no Plotting done in the code.

**For solution check clustering.py**

## Day 2 - Recommendation systems and Deep Learning

### A) Netflix Movie Recommendation system
- this project find common points in the movies from Netflix movie database and recommends a movie to the user.
 
compressed matrices will give the result of recommendation

pick k as hyperparameter to get the width of the matrix
- parameters that we get to choose to improve the machine learning model are called hyper parameters.
- wider the matrix good are the approximations

 **ALS alternative for SVD** 
  SVD needs matrix should be dense and in this case we have a sparse matrix, so we use ALS(Alternating Least Squares) compress the matrix.
 ALS works well with sparse matrices and easily parallelizable.

 **Defining the error**
  for a recommender we use mean square error distance between our given matrix and our approximation as a starting point.

**Avoid Overfitting**

**Drawbacks of ALS** 
 we need to retrain the entire model everytime we add a new user.


### B) Deep Learning using Tensorflow

Neural networks
 - width of network corresponds to no of dimensions in the data(No of rows)

**Back propagation**

GitHub Repo giving a very good explanation about backpropagation [Chris Olah](http://colah.github.io/posts/2015-08-Backprop)

YouTube video about Backpropagation [3Blue1Brow](https://www.youtube.com/watch?v=Ilg3gGewQ5U)


**Digit Recognition using MNIST dataset**

placeholders - variables that are to be loaded into the network.

keep_prob - how many neurons need to be ripped out of network. 

dropout - 

having more parameters leads to overfitting in deep learning.
so as a regularization technique we rip out a bunch of neurons in a random nature during training this is called as dropout.

**Some FAQs**

***

 - why not increase no of neurons instead of removing them ??

sol) because adding new neurons will increase the weights attached to that neurons.

 - how to chose a hyperparameters ??

sol) choose the latest paper about the area of interest and start with the hyperparameters they left. 

- Depth, width of network / Depth vs Width??

sol) Depth : no of layers in the network, [Question in Stack Overflow](https://stackoverflow.com/questions/32294261/what-is-depth-of-a-convolutional-neural-network)

Width : No of units in each layer is the width, [Power of neural network : a view from width](https://arxiv.org/pdf/1709.02540.pdf)

Depth vs Width : a hyperparameter that we need to choose based on the area of research.

questions related to dropout, NN -- 

- what happens to the weights connected to the neurons being removed ??

- do they get removed every iteration ??

- Are no of neurons same or different for each convolutional layer ?? 


***


Paper about LSTM : [LSTM:A Search Space Odyssey](https://arxiv.org/pdf/1503.04069.pdf)

Real time demo of CNN : [CNN Visualization](http://scs.ryerson.ca/~aharley/vis/conv/flat.html)
