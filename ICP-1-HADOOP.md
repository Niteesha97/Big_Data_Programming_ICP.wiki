# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
Given there are two dataset files and we need to do the following steps and also the visualization of the result file using HUE. The steps are : 
•Use the given dataset
•Load it in hadoop hdfs
•Use the secondfile
•Append it to the first file
•Finally display the data using hue

## PROCEDURE
* First we should download the first dataset  and load it into the hadoop hdfs from the local system using the command
   
    ### hadoop fs -copyFromLocal '/home/cloudera/Downloads/shakespeare.txt' shakespear.txt
* Now we have to append the second file to the shakespear.txt file by using this command
    ### hadoop fs -appendToFile '/home/cloudera/Downloads/word_list.txt' shakespear.txt
* Now we can see the result file that is shakespear.txt file using the following command
     ### hadoop fs -cat shakespear.txt
* we have enter all the command in the terminal of the cloudera as shown in the below screenshot

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-1/DOCUMENTATION/3.PNG)

* Next we have to do the visualization is done using HUE. This is done by opening the mozilla browser and in that open HUE. After opening it browse the files and in that select shakespear.txt file which is present in HDFS which are shown in the below screenshot.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-1/DOCUMENTATION/4.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-1/DOCUMENTATION/5.PNG)

Here the appended file is shown above which is the final result.

## VIDEO LINK
    ### https://www.youtube.com/watch?v=F_20Nnfd4LM&list=UUKgu6LuW7IEIxXO9rihOYMQ&index=4
