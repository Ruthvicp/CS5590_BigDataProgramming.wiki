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
a) Create spark data frame and change the StructType of the columns

b) Perform certain operation to find insights on the data frame

c) Comparing  RDD vs Data Frame using queries

### Approach

#### Insights on DataFrame :
We load the fifa WorldCupMatches.csv and find the details regarding attendace, summary, semi-final games, 2014 worldcup etc

#### RDD vs DataFrame :
We perform similar queries on both of them to find the query and syntax complexity. Also we write sql queries on the spark DataFrame to get the same results

### Workflow

#### Insights on Fifa DataFrame : 

* Creating data frame
* Changing StructType
* Performing filter,groupby,crosstab,dropna etc

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Fifa_1_code.JPG)

#### RDD vs Data Frame :

####1. Find the host country and the top 10 highest no. of total goals scored

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Fifa_2_Q1.JPG)

#### 2. Find the year where hosting country = winning country 
#### 3. Find the world cup matches details for the years ending in Zero

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Fifa_2_Q2Q3.JPG)

#### 4. Find the statistics of world cup 2014
#### 5. Find the years, details in which maximun(64) no. of matches were played

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Fifa_2_Q4Q5.JPG)

### Datasets & parameters
The data set can be downloaded from https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv
I have used 1. WorldCupMatches.csv 2. WorldCups.csv

### Evaluation

####The output for the insights on data frame is given below

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_1_2.JPG)

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_3_4_5.JPG)

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_6_7_8.JPG)

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_9.JPG)

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_10.JPG)

#### The output for part 2 - RDD vs DF are given here

#### 1. Find the host country and the top 10 highest no. of total goals scored
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_2_Q1.JPG)

#### 2. Find the year where hosting country = winning country 
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_2_Q2.JPG)

#### 3. Find the world cup matches details for the years ending in Zero
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_2_Q3.JPG)

#### 4. Find the statistics of world cup 2014
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_2_Q4.JPG)

#### 5. Find the years, details in which maximun(64) no. of matches were played
![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Output_2_Q5.JPG)

### Conclusion

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/blob/master/Lab/Lab3/Documentation/Comparision.JPG)

 RDDs of Apache spark offers low-level functionality and control Whereas datasets offer higher functionality

### References

* https://datascienceplus.com/dataframes-vs-rdds-in-spark-part-1/
* http://stevekrenzel.com/finding-friends-with-mapreduce
* https://www.coursera.org/lecture/big-data-analysis/rdd-vs-df-vs-sql-fGalE