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

