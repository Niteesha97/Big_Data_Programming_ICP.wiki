# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

# OBJECTIVE-
1.Spark Streaming using Log File Generator: 
Spark Streaming using log file generator. 
2.Spark Streaming for TCP Socket: 
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

# TOOLS USED
* Pycharm with spark 

# APPROACHS
# LOG FILE GENERATOR
# CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/filecode.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/streamingcode.PNG)

In this code above it shows the log file generation in data streaming. In file code when we run it it creates 30 files one after the other in a interval of 5 seconds and these files are stores the content from lorem.txt using the code and all the files created under the log folder. Whereas in the streaming code it creates the streaming of data from the txt files that are created from the file.py code. streaming will execute each in 3 seconds of time and here we are finding the word count from each file we are reading. First we run the file.py code and the log txt files creation continues and at the same time the streaming.py code also executes where we see the word count. Below are the screenshots which show the output.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/fileop.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/streamingop.PNG)

## TCP SOCKET 
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/tcpcode.PNG)

In the above code first we create the streaming context with 2 threads and batch interval of 5 and a dstream is created which connect to hostname and port number. First here the lines are divided into words then we count each word in each batch and we print them. First we execute the tcp.py in pycharm while on the same side we need to open the command prompt and use netcat. for that first we need to install netcat. after installing while running the program we need to type the **nc -l -p port number** command then type some words. These words will be shown as the output in the execution part. Below you can see the outputs screenshot.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/netcat.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%204/DOCUMENTATION/tcpop.PNG)

## REFERENCES
* https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html