## Name: Kothinti Niteesha
## CLASS ID : 14
## COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
* Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
* Implement Breadth First Search in Graph in Apache Spark

## TOOLS USED
* Intellij IDE using the scala plugin

## APPROACH
## MERGE SORT
Merge Sort is Divide and Conquer method which divides the input array in two halves where it calls for the two halves. Then it merges sorted halves. The merge function is used for merging two halves and merge(arr, l, m, r) is key process which assumes that arr[l..m] and arr[m+1..r] are sorted and merges sorted sub-arrays into one. In this two functions are used for the sorting which are merge and mergesort. merge is used for merging several number of splitted array where mergesort is to sort array by splitting upon the mid-value. 

## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/C1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/C2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/C3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/C4.PNG)

Here array is given as input that is,

 arr = Array( 4,70,1,666,324,45)

This array is sent to mergesort() where the mid value is found out by dividing the first and last value by 2. divison function is called and then the merge is also called where the lengths of each sub arrays are found in which left and right arrays are created temporarily.  Loading and comparison on these two arrays are done. Here the elements which is less than the other one in another array that is put in the merged array. Below depicts the output for the following code.

## OUTPUT 

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/op1.PNG)

## BREADTH FIRST SEARCH
The breadth first search is the algorithm for traversing tree and it starts with the tree root and the goes to all the neighbouring nodes at the present depth to moving on to the nodes in the next level. In this method the visited node is marked so we do not come back to the visited node. In this cod configurations are done and spark context is set. 

## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/C2-1.PNG)

In this code the graph is given in the form of the lists which are the sequence of elements which are implemented in the form of linked list and bfs fuction defined with several parameters.  Then bfso function have the elements of list and also visited list which contans the vertices already visited. then, the graph is passed to flatmap and filternot function unfilters all the visited nodes. Here if the neighbors are found empty then it is visited or they are set to be visited. Below is the output for the following code.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP2/DOCUMENTATION/OP2.PNG)

## REFERENCES
* https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala
* https://dzone.com/articles/how-could-scala-do-merge-sort





