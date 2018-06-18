#### Team Id : 14
#### Member 1 : Ruthvic Punyamurtula
#### Class Id : 16
#### Member 2 : Shankar Pentyala
#### Class Id : 15


***


**Source Code : [Click Here](https://github.com/Ruthvicp/CS5590_BigDataProgramming/tree/master/Lab/Lab1/Source)**

**Video/Demo : [Youtube-click here](https://youtu.be/ppwkEDYgeio)**

***

### Introduction
This lab assignment deals with understanding the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends concept. The second part deals with comparison of Hbase and Cassandra based on a use case and user own data set.

### Objective

**1. Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. 
     Show your implementation through map-reduce diagram**

### Approach

First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D"
Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

### Workflow

Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "tab". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/MutualFriend/map.JPG)

Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B). 

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/MutualFriend/reduce.JPG)

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Documents/MutualFriend/main.JPG)

### Data set and Parameter

The input file for this can be found at https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab1/Source/MutualFriend/Input3/demo.txt

### Evaluation
Hadoop map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation

### conclusion
Representing the mutual friends problem using the map reduce diagram
![](https://camo.githubusercontent.com/eda57dee1ff844e17da9277ea7d392574e07ed2e/68747470733a2f2f707265766965772e6962622e636f2f695238726f512f6d61707265647563656469616772616d2e706e67)

***


### 2. No SQL comparison - Cassandra Vs Hbase

### Introduction
Consider the use case of Netflix. We create a Netflix users database model in order to find the users based on region, last activity of trial users, find the paid users and their favorite genre to provide recommendations to the user.

### Objectives
a)Consider netflix use case and use a simple data set. Describe the use case considered based on your assumptions, report the data set, its fields, datatype etc.

b)Use HBase to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important. 

c)Use Cassandra to implement a Solution for the use case. Report at least 3 queries, their input and output. The query’s relevance towards solving the use case is important.

d)Compare Cassandra and HBase for your use case. Present a table with comparison of your use case being implemented in both NO SQL Systems. 

### Approach
**Cassandra :** 
Create a table in Cassandra to store the data set as shown below.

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