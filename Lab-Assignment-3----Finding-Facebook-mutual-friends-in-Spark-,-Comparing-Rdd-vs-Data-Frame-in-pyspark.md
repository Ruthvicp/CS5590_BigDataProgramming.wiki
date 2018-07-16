#### Team Id : 14
#### Member 1 : Ruthvic Punyamurtula
#### Class Id : 16
#### Member 2 : Shankar Pentyala
#### Class Id : 15


***


**Source Code : [Click Here](https://github.com/Ruthvicp/CS5590_BigDataProgramming/tree/master/Lab/Lab3/Source)**

**Video/Demo : [Youtube-click here](https://youtu.be/ppwkEDYgeio)**

***

### Introduction
This lab assignment consists of finding Facebook mutual friends using Spark as the first part.  The second part deals with comparison of RDD and Data Frame in PySpark based on Fifa data-set.

### Objective

**1. MapReduce algorithm for finding Facebook common friends on Apache Spark**

### Approach

First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D"
Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

### Workflow

Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "<Space>". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/MF_code.JPG)

Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B). 

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

### Data set and Parameter

The input file for this can be found at https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Source/facebook_combined.txt

### Evaluation
Map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation

### Output
The snapshot for the output is given below
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/MF_Cutput.JPG)

### conclusion
Representing the mutual friends problem using the map reduce diagram
![](https://camo.githubusercontent.com/eda57dee1ff844e17da9277ea7d392574e07ed2e/68747470733a2f2f707265766965772e6962622e636f2f695238726f512f6d61707265647563656469616772616d2e706e67)

***


### 2. RDD Vs Data Frame in PySpark

### Introduction
Consider the fifa dataset and perform certain operation and queries on RDD and DataFrame and find the comparison

### Objectives
a)Create spark data frame and change the StructType of the columns

b)Perform certain operation to find insights on the data frame

c)comparing the RDD vs Data Frame using queries

### Approach
**RDD vs DataFrame :** 
We perform similar queries on both of them to find the query and syntax complexity. Also we write sql queries on the spark DataFrame to get the same results

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Cassandra/createTable.JPG)

**Hbase :** 
In Hbase as well, create a similar table to process the Netflix users data.

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Hbase/createTable.JPG)

### Workflow
**Cassandra Queries : **
* Insert data 
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Cassandra/InsertData.JPG)

* Find inactive users
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Cassandra/inactiveUser.JPG)

* Find paid users
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Cassandra/paidUsers.JPG)

* Find trial end date of a new user
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Cassandra/trailUser.JPG)

**HBase Queries :** 

* Find trial users
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Hbase/trialusers.JPG)

* Find users who watched a particular movie on netflix
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Hbase/userActivity.JPG)

* Find the region and other personal details of user
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/Hbase/userCountry.JPG)

### Datasets & parameters

The input data set for both cassandra and hbase can be found [here (Netflix data)](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Source/netflix.csv)

### Evaluation
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/comparison.JPG)

### Conclusion
Cassandra Key characteristics involve High Availability, Minimal administration and No SPoF (Single Point of Failure) other side HBase is good for faster reading and writing the data with linear scalability.

### References

* https://www.educba.com/hbase-vs-cassandra/
* https://www.linkedin.com/pulse/real-comparison-nosql-databases-hbase-cassandra-mongodb-sahu/
* http://stevekrenzel.com/finding-friends-with-mapreduce