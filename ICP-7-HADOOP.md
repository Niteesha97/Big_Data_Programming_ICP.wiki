# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
Write a document and include your CQL screen shots for the commands below. Use the datasets provided to you in class and create a KEYSPACE with the name “bigdata” . You have the flexibility to change data according to your requirements.
1.List the empno,ename,jobtitle,and hiredate of employee from the employee table.
2.List the name,salary of the employees who are clerks.
3.List the name,job,salary of every employee joined on ‘december 17,1980’.
4.List name and annual salary of all the employees.
5.List the department name & deptno for departments having deptno.>=20
6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.

## DATASET
We use the following dataset from the below link.
https://umkc.app.box.com/s/nvp8gmyxg6ina8txhxr4zc1asmqxfawm

## TOOLS USED
* Cassandra to be downloaded from datastax
* python version must be 2.7.
* JDK is needed.

## APPROACH
First we need to install the cassandra file in windows and after that open command prompt and go to that bin folder and type cassandra to start cassandra server. Then open an another command prompt and type cqlsh to start the server simuntaneously. Then enter the following queries which will be shown below. First we need to create the table and give the column names accordingly and then we need to load the given dataset that is the csv file into the created table. Before that create the keyspace. Below are the screenshots which show creation of keyspace, table, and loading the csv file into the table.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/2-1.PNG)

## QUERY-1
Show the details of employee name,number,jobtitle and hiredate 

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/q1.PNG)

## QUERY-2
Display the empname and salary of the employees who are clerks.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/Q2.PNG)

## QUERY-3
Display empname,jobtitle and salary of all the employees where the hire date is december 17,1980

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/Q3.PNG)

## QUERY-4
Display empname and annualsalary of all employees

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/q4.PNG)

## QUERY-5
Display department and its number of all the employees whose department number is greater than or equal to 20.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/q5.PNG)

## QUERY-6
Display employee name,salary and their manager values where salary is equal to 500.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/Q6.PNG)

## BONUS
I have taken the catfood.csv dataset in this question. the below screenshot depicts the creation of table,loading of csv file.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/3.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/3-1.PNG)

* This query displays the item id and brand name of the foods whose flavor is chicken.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/3Q1.PNG)

* This query displays the average of all the can_prices given.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-7/DOCUMENTATION/3q2.PNG)

