# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
We have given two datasets books.csv and films.csv. Using the two datasets we need to write 5 queries on each dataset. Bonus question includes the proximity search,fuzzy search and partial match.

## TOOLS USED
Solr is designed for full-text serach. The datasets are in the format of csv which are loaded into solr by doing modifications in the schema.xml file. Then the queries are created and are executed on solr.

## Schema.xml file
It is of the films dataset where the modifications are made.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/SCHEMA%20FILE.PNG)

## QUERIES ON BOOKS DATASET
* List of rows where the name of the book includes Game of thrones

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/b1.PNG)

* Displaying all the rows which have the prices between 5.00 and 7.99

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/b2.PNG)

* Showing all the rows where instock includes true

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/b3.PNG)

* Displaying all the rows which have the genre as scifi

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/b4.PNG)

* list all rows which have the genre as fantasy not the scifi and the catergory is book

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/b5.PNG)

## QUERIES ON FILMS DATASET
* Displaying rows where the movies are directed by lee sang il

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/f1.PNG)

* Proximity serach on the value of 2 on directed_by

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/f2.PNG)

* list all rows where movies are released on particular date

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/f3.PNG)

* list rows where genre is disaster film

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/f4.PNG)

* displaying the rows the movies are released between the following dates

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/f5.PNG)

## BONUS 
* Fuzzy search  where 70% is matched

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/fuzzy%20search.PNG)

* Proximity search

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/ICP-6/DOCUMENTATION/proximity.PNG)

