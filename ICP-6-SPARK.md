# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

# OBJECTIVE-
Graph Frames in Pyspark/ Scala 
Consider the datasets attached below
Part –1:
1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2. Triangle Count
3. Find Shortest Paths w.r.t. Landmarks
4. Apply Page Rank algorithm on the dataset.
5. Save graphs generated to a file.

# DATASET
  https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv

# FEATURES
* Intellij with scala plugin

# APPROACHES
## IMPORTING DATASET AND CREATING DATAFRAMES
Here we are importing the stations.csv and trips.csv files and are creating the dataframes on the import statement and also printing the schema. We can see from the screenshot below.

## TRIANGLE COUNT
Triangle count do compute the number of triangles passing through each vertex. The algorithm for the triangle cout is as follows:
* First, Computes set of neighbors for each vertex
* For each edge it computes intersection of sets and sends the count to both vertices.
* Then Compute the sum at each vertex and then we divide by two since each triangle is counted twice.
In this below code we have used trianglecount.run() to remove if any duplicates or any self edges are there.

The output for the given column id and the count is shown below.


## SHORTEST PATH
In the below code we compute the shortest path it took from source to destination with respect to landmarks. The shortest path in scala is nothing but the Dijkstra's algorithm. In this algorithm we compute the shortest path from the given source to the target node in a directed graph that is the path with the smallest weight between them.



The output for the shortest path is given as below.


## PAGE RANK ALGORITHM
Page rank algorithm is the algorithm used by google search to rank weights in their search engines and this is named after larry page. PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.In this below code we run the page rank until convergence to tolerance and then displaying the final results.


The output is show below.


## GRAPHS SAVED IN FILE





