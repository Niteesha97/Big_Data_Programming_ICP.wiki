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

In this approach we have to first find the given number is even or odd. For this if the number is divided by 2 and if the remainder is '0' then the number is found out to be even or else the number is odd. Here also we have two classes, the mapper class differentiate the odd and even categories whereas the reducer class aggregation of all these numbers are been done and also the count is displayed as in how many odd and even numbers are present from the input file.

### INPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/input%202.PNG)

### OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/output%202.PNG)

In this output we can see the number o even and odd numbers from the given list in the input file.

## APPROACH-3
In this approach we have to find the frequency of characters using the approach-1 and from given input display the output using the map reduce algorithm.

### CODE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%203.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/code%203-2.PNG)

The above code is same as the approach-1 code but the difference here is tokens are split in form of character wise and find the count for the characters for the given phrase present in the input.

### INPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/input%203.PNG)

### OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-2/DOCUMENTATION/output%203.PNG)

In the above screenshot we can see that count of each character from the given input.

## VIDEO LINK
   https://youtu.be/SMMP5edXWeQ
