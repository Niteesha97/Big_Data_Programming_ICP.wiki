# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
* Counting the frequency of words in the given input with MapReduce algorithm
* Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm
* Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm

## TOOLS USED -
* Intellij IDE(Maven) 
* Cloudera
* Virtual Box
* Java

### The pom.xml file in intellij is modified and is shown below in the screenshot.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/pom%20file.PNG)

## APPROACHE-1
In this approach we have to count the frequency of the words given in the input file using the map reduce algorithm.

### CODE SNIPPET

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%201-1.PNG)

In the above code we can see there are two classes used one is mapper and other is reducer. 
Here in the mapper class we take the text present in input text file and tokenize into words and form the key value pair with the words present. The keys are in the form of the words from the text file whereas the values are in numeric form as '1'. 
In the other class that is reducer class all the keys come together and values having common keys are added up in order to find the frequency of the word. At last the result is shown.

### INPUT TEXT FILE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/input%201.PNG)

### OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/output%201.PNG)

In this above screenshot you can see the count for each word is shown at the side.

## APPROACH-2
In this approach we find the frequency of the odd and the even numbers for the given input file which contains the different numbers using the map reduce algorithm.

### CODE SNIPPET
![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%202.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%202-2.PNG)


