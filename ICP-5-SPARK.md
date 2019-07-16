# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

# OBJECTIVE-
Graph Frames in Pyspark/ Scala
* Consider the datasets attached above
Part –1:
1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2. Concatenate chunks into list & convert to DataFrame
3. Remove duplicates
4. Name Columns
5. Output DataFrame
6. Create vertices
7. Show some vertices
8. Show some edges
9. Vertex in-Degree
10. Vertex out-Degree
11. Apply the motif findings.

* Bonus
1. Vertex degree
2. what are the most common destinations in the dataset from location to location.
3.  what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a 
    pure trip sink. A station where trips end at but rarely start from.
4. Save graphs generated to a file.

## DATASET
* https://umkc.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb

## PART-1
## IMPORT THE DATASET AND CREATE THE DATAFRAMES

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C1.PNG)

Here we are importing the stations.csv and trips.csv files and are creating the dataframes on the import statement and also printing the schema. We can see from the screenshot above.

## CONCATENATION

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C2.PNG)  

In this code we are concatinating two columns of the station data that are the longitude and latitude and the output is shown as below.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC2.PNG)

## REMOVING DUPLICATES AND NAMING COLUMNS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C3.PNG)

In this code for removing the duplicating we are using the distinct function on the id column of the station dataset. The distinct function here retrives the unique values for the particular column id and removes the duplicates present in the column. Whereas also we are renaming the columns in both the datasets. From above code we can see that the column 'name' of the station data is renamed to 'id' and from the trip table the columns of 'start station' and 'end station' is renamed into 'src' and 'dest'.

## OUTPUT DATAFRAME

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C5.PNG)

As we already created the dataframes for the datasets from the import statement itself, here in this code we are displaying the dataframes. Below is the output.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC51.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC52.PNG)

## CREATING VERTICES AND DISPLAYING THEM.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/6%2C7%2C8.PNG)

In this code we are first creating the vertices from station dataset and edges from the trips dataset. Then we are displaying the vertices and edges as you can see below.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC7.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC8.PNG)

## VERTEX IN DEGREE AND OUT DEGREE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/9%2C10.PNG)

In this code we are getting the in and out degrees and we are ordering it by descending order and only displaying 5 values. Below is the output.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC9%2C10.PNG)

## MOTIF FINDINGS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/C11.PNG)

In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. We are displaying the possibilities here. The output is shown below.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OC11.PNG)

# BONUS
## VERTEX DEGREE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/B1.PNG)

In this code we are taking the column start station from station data and column name from the trip data and rename into id and we are performing the union function on them and bringing out the vertex degress and only displaying the first 5 of them. The output is shown below.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OB1.PNG)

## COMMON DESTINATION

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/B2.PNG)

In this code we are selecting the destination and count of it from the trip data and grouping it by destination column and giving the limit as 3. The output is shown below.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OB2.PNG)

## HIGH IN DEGREE AND FEW OUT DEGREE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/B3.PNG)

In this code we are creating the in and out degree views and selecting the indegree, outdegree and id and joining them with inclusion of ids. Then creating the bonus4 view and selecting the id from bonus4 as ordering indegree as ascending and outdegree as descending and displaying them.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OB3.PNG)

## SAVE GRAPHS IN FILE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/B4.PNG)

In this the created graphs are savesd into the csv files on desktop.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP5/DOCUMENTATION/OB5.PNG)

## REFERENCES 
* https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html
* http://www.twesdai.com/2017/09/15/motif-analysis-using-apache-spark-graphframes/

