# Welcome to the HPC-Workshop wiki!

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