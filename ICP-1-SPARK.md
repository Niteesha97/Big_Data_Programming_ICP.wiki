# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

# OBJECTIVE-
1. Write a spark program with an interesting use case using text data as the input and the program should have at least Two Spark Transformations and Two Spark Actions. present this for the word count using map reduce paradifm.
2. Secondary Sorting in Map Reduce Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.
3.BONUS Question : using at the word count example above, count the frequency of characters and Implement the example using character count in the given input with Map Reduce algorithm.

# TOOLS USED
* Intellij IDE with scala programming language

# CONFIGURATIONS
The following libraries have been added to the build.sbt file.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/build.sbt.PNG)

# APPROACH
## WORD COUNT PROGRAM
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/C1.PNG)

In the above code it depicts that first, we give few words to the input file and then word wise count is made based upon the regular expression which is given in the above code. Then we generate the output for the input. Map and flatmap that is foreach and take() transformations are used in this. So when we run the code we get the following output which will be shown below showing the input file also.

## INPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/INP1.PNG)

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/OP1.PNG)

## SECONDARY SORTING
##CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/c2.PNG)

The secondary sorting is performed in the above code and it is the technique where all the keys and values both are stored in the map reduce phase and the splitting of the data in the code is done using ','. By the spliiting of the data the mapping, sorting of data and the partitioning is also done. Here grouping of data is done based on composite key and first the groupig is done and then sorting is followed. Below shows the input file and generated output files.

## INPUT 

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/inp2.PNG)

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/op2-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/op2-2.PNG)

## BONUS
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/c3.PNG)

It is same approach as the word count where the regular expression is changed and the character count is done. Below are the following input and the output files.

## INPUT 

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/inp3.PNG)

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP1/DOCUMENTATION/op3.PNG)

## REFERENCES
* http://codingjunkie.net/spark-secondary-sort/
* https://dzone.com/articles/wordcount-with-spark-and-scala

