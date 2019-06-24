# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
1.Import and export mySQL Tables to HDFS using sqoop.
2.Create Hive Tables through HQL Script and import and export tables to Relational Databases using sqoop.
3.Perform three queries from the given text file present in the system.

## TOOLS USED
Sqoop is designed for transferring bulk data between hadoop and relational databases and also imports and exports data  from external databases into hdfs and hadoop to external structured databases. Dataset here is used for the wordcount, statistics of data and identifying patterns using regular expressions. Here we use mysql,hive and sqoop.

## PROCEDURE
Sqoop and mysql connector is downloaded and installed as per the ppt slides after that you can see the versions they are in.

## APPROACH-1
In this we first start mysql and create a table and put data in it and using the import statement all the data are transferred from mysql to hdfs. Then again create a table with the same parameters on mysql and do not put any data, we will use the export command to transfer the data from hdfs to mysql.Now you can view the table with the data in mysql. Below are the screenshots shown regarding the approach and time taken for each process.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/3-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/4.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/5.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/6.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/7.PNG)

## APPROACH-2
In this approach we do as the above one but the data is been tranferred between mysql and hive using import and export commands. Below you can find the screenshots.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-4.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-5.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-6.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part2-7.PNG)

## APPROACH-3
In this i have used the text file already present in the system that is shakespear.txt file. In this we load the data into mysql and then it is imported into hive. Below are the screenshots regarding the process.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-4.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-5.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-6.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-7.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-5/DOCUMENTATION/part3-8.PNG)



