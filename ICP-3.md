# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
To create the matrix multiplication program using map reduce algorithm.

## TOOLS USED -
* Intellij IDE(Maven)
* Cloudera
* Virtual Box
* Java

## APPROACH-
### CODE SNIPPETS
![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/code1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/c2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/c3.PNG)

In this we have two phase classes that are the mapper and reduce classes and one main class for the matrix multiplication. Suppose we have two matrices as m and n and in the mapper phase, for each element in both matrices are divided into the key and value pairs so the tuples for m matrix is in the form of (i,j,mij) and n matrix tuples are (j,k,njk). In this phase the key and value pairs are formed in the form of (i,k)(m,j,mij). After this it goes to the reducer phase where the pre-processing is done which meant the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.

### INPUTS
Here the input which have taken are as follows:

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/input1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/input2.PNG)

### OUTPUT
![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-3/DOCUMENTATION/output.PNG)

Here we can see the output obtained by map reduce algorithm.

### REFERENCES
https://umkc.app.box.com/s/yw5lik00vz78z8fxyfrqg0hhnfah99tl
https://stackoverflow.com/questions/9708427/hadoop-matrix-multiplication

