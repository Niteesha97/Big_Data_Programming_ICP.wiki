# Name: Kothinti Niteesha
# CLASS ID : 14
# COURSE : BIG DATA PROGRAMMING

## PROBLEM 1
## OBJECTIVE-
Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop and Show your implementation through map-reduce diagram .

##APPROACH
 let us consider an example for the map reduce problem.
let us take user and friends list:

              USER                FRIENDS

               A                  B,C,D

               B                  A,C,D,E

               C                  A,B,D,E

               D                  A,B,C,E

               E                  B,C,D

According to map reduce algorithm we have steps as:

* input phase - categorization is done to al inputs above.
* dividing phase - given data is splitted into individual ones and each one has one value or input.
* mapping phase - in this phase mapper divides it into key and value pairs.

the pairs are as follows:

1. For A -B,C,D
    
     (A,B) - B,C,D
     
     (A,C) - B,C,D

     (A,D) - B,C,D

2. For B - A,C,D,E

     (B,A) - A,C,D,E

     (B,C) - A,C,D,E
  
      (B,D) - A,C,D,E
     
     (B,E) - A,C,D,E

3. For C - A,B,D,E

      (C,A) - A,B,D,E

      (C,B) - A,B,D,E
 
      (C,D) - A,B,D,E

      (C,E) - A,B,D,E

4. For D - A,B,C,E

     (D,A) - A,B,C,E 

     (D,B) - A,B,C,E
 
     (D,C) - A,B,C,E

     (D,E) - A,B,C,E

5. For E - B,C,D

     (E,B) - B,C,D

     (E,C) - B,C,D

     (E,D) - B,C,D

* Shuffle phase - in this phase values are been grouped with their keys which is kept to input to redcing and is as follows:

      (A,B) - (A,C,D,E) (B,C,D)
      
      (A,C) - (A,B,D,E) (B,C,D)

      (A,D) - (A,B,C,E) (B,C,D)

      (B,C) - (A,B,D,E) (A,C,D,E)

      (B,D) - (A,B,C,E) (A,C,D,E)

      (B,E) - (A,C,D,E) (B,C,D)

      (C,D) - (A,B,C,E) (A,B,D,E)

      (C,E) - (A,B,D,E) (B,C,D)

      (D,E) - (A,B,C,E) (B,C,D)

* Reducing phase - based on the above data the intersection is done.

outputs are:

      (A,B) - (C,D) this means that a and b have common friends as c and d
      
      (A,C) - (B,D)

      (A,D) - (B,C)

      (B,C) - (A,D,E)

      (B,D) - (A,C,E)

      (B,E) - (C,D)

      (C,D) - (A,B,E)

      (C,E) - (B,D)

      (D,E) - (B,C)

## CODE

* MAP PHASE
In this phase the splitting is done on user and friends list given in the input and also using  'tab' and here the keys 1 and 2 can be in the form of (1,2) or (2,1)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/C1.PNG)

* Reducing and main class 
in this phases the reducing is done based upon the key,value pairs which are obtained above and in main class we concate the mapper and reducer classes.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/C2.PNG)

* pom.xml file

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/xml.PNG)

## INPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/INPUT.PNG)

## OUTPUT

 ![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/OPTPUT.PNG)

## CONCLUSION

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/FACEBOOK/DOCUMENTATION/11.PNG)

# PROBLEM 2
## OBJECTIVE -
To determine the average response time of the documents and frequencies of each term.

## APPROACH
In this the map class will determine all the similar keys and do the average operation and in reduce phase the sum operation is done and parameter count is guven which shows the count of iterations. for finding the average the sum is divided by total number of items given.

procedure - 
* map phase - in this phase the splitting is done by using ',' and keys are determined and the response time s also present.
* reduce phase - the data is grouped here by taking previous key value pairs.
* main class - concates the map and reduce phase.

## SNIPPETS

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/SUM/DOCUMENTATION/code1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/SUM/DOCUMENTATION/c2.PNG)

## INPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/SUM/DOCUMENTATION/ip1.PNG)

## OUTPUT

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/SUM/DOCUMENTATION/op1.PNG)

## POM.XML FILE

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/HADOOP%20MODULE/LAB1/SUM/DOCUMENTATION/xml.PNG)

# PROBLEM-3
## OBJECTIVE
Take any of the datasets given and write 10 queries in hive and solr both. we need to  write both complex and innovative queries. Use built-in functions in your queries and Complex queries are used for Solr queries.

## TOOLS USED
* Cloudera
* Command line interface
* Solr in cloudera
* superhero dataset is used.

## Dataset
Super Heros Dataset https://www.kaggle.com/claudiodavi/superhero-set/data

## APPROACH
## HIVE

### QUERY-1


