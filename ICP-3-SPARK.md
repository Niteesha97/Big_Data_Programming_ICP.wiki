# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

# OBJECTIVE-
Perform DataFrames & SQL in Scala/Pyspark by Considering the dataset given 
1.Import the dataset and create data frames directly. 
2.Save data to file.
3.Check for Duplicate records in the dataset.
4.Apply Union operation on the dataset and order the output by CountryName. 
5.Use Groupby Query based on treatment.
6.Apply the basic queries related to Joins and aggregate functions.
7.Write a query to fetch 13th Row in the dataset.

# TOOLS USED-
* Intellij with the scala plugin.
 
# DATASET
        https://umkc.box.com/s/xaaz45tnk2k1j51gnm2f7zt9vin9v12b

# APPROACHES
## IMPORT, SAVE, UNION AND GROUP
## CODE SNIPPETS
![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/UNION.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/GROUPCODE.PNG)

In the above code you can see that first we download the dataset into our system and then using sqlcontext we read and then load the data which is in the format of csv file. After that the loaded data is saved into a file and tablename is specified. In this union query we take the care optics column which contains yes,no and not sure data in it and when we apply union on it first the union is done on yes and no and gives out the common ones in them and the it is ordered by another column. Whereas in the group by query it done on the treatment column. The outputs for the queries are shown below.

## OUTPUTS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/UNIONOP.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/GOUPOP.PNG)

## DUPLICATE RECORDS
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/DISTINCT.PNG)

In this code we are checking the duplicate records for the dataset. here we are selecting count and the column 3which is grouped by column 3 and the count should be greater than 1. Below is the output for the query.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/DISTINCTOP.PNG)

## FETCHING 13TH ROW
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/FETCHC1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/FETCHC2.PNG)

In this code first we import ,load and save the data into the file. Then in this query take is used to retrive a specific row in the table or the csv file and it is extended by .last as it eliminates all the other rows except for the mentioned row in the brackets. The output is shown below.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/FETCHOP.PNG)

## JOINS
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/JOINC1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/JOINC2.PNG)

In this code we show how we join two tables using the join operation. Here we loaded the same table twice and then divide into two tables. so, the original size of the file here is twice of the original csv file. Then we apply the join query on column 3 of first table to the column 3 on second table on selecting the column 3,4 on first and second tables. Following is the output shown.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/JOINOP.PNG)

## AGGREGATE FUNCTIONS
## COUNT
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/COUNTC.PNG)

In this code after loading and saving the data into the file. The count query depicts the total count of the column 1 that is the age. Following is the output shown.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/COUNTOP.PNG)

## SUM
## CODE SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/SUM.PNG)

In this code after importing, loading and saving the data into the file. The sum query shows the total sum of the first column which is the age column of the persons where sum is the addition of individual age of the person. Following shows the output of the query.

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%203/DOCUMENTATION/SUMOP.PNG)

## REFERENCES
* https://spark.apache.org/docs/1.6.0/sql-programming-guide.html
* http://allaboutscala.com/big-data/spark/