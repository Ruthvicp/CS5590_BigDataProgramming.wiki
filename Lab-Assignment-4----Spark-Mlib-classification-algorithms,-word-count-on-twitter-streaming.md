#### Team Id : 14
#### Member 1 : Ruthvic Punyamurtula
#### Class Id : 16
#### Member 2 : Shankar Pentyala
#### Class Id : 15


***


**Source Code : [Click Here](https://github.com/Ruthvicp/CS5590_BigDataProgramming/tree/master/Lab/Lab4/Source)**

**Video/Demo : [Youtube-click here](https://youtu.be/-1_HU-uJ5Kg)**

***

### Introduction
This lab assignment consists of using Spark MLlib classification alogirthms on the given data set and also run the word count on the twitter streaming data.

### Objective

**1. Classification Algorithms used are - Decision Tree, Naive Bayes, Random Forest**

### Approach

Read the data set and convert the column data from string to float/double type. We perform the classification based on
the columns "Month of Absence", "Day of the week", "Height", "Travel expenses", "Distance" ,"Body Mass Index". 

### Workflow

We split the data into train-70%, Test-30%. Finally we evaluate the model and predict the results of the test data set.
Then calculate the confusion matrix using the above columns and find the precision and recall values.

#### 1. Decision Tree

We create a vector assembler on input data columns "label (Height)" and "Distance" and use the DecisionTreeClassifier on indexedlabel and indexed features

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/DT_code.JPG)

#### 2. Naive Bayes

For the same data set and columns we perform naive bayes to find the prediction for absenteeism at work

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/NB_code.JPG)

#### 3. Random Forest

We use Random forest Classifier for the input columns height and distance and create a vector assembler on this indexed data. 

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/RF_code.JPG)

### Data set and Parameter

The input file for this can be found at 
https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Source/Absenteeism_at_work.csv
and also at  https://archive.ics.uci.edu/ml/datasets/Absenteeism+at+work

### Evaluation
we compare the results - Accuracy and Error calculated using the above classifier and pick the best possible based on highest accuracy or lowest error

### Output

The snapshot for the output for **Decision Tree** is given below

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/DT_op.JPG)

The snapshot for the output for Naive Bayes is given below

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/NB_op.JPG)

The snapshot for the output for Random Forest is given below

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/RF_op.JPG)

### conclusion

Based on the accuracy, for the columns chosen, Decision Tree has the highest accuracy of 95 %
and the lowest error of 5%. Also the confusion matrix is plotted for all the 3 classifications
and is shown in the above output images

***


### 2. Word count on Twitter streaming data

### Introduction

We create a streaming context on a host and bind it to an available port and send the streaming context on it.
Once the receiver starts listening to the same port, then the data is sent across. On this data we perform the
word count to get the results.

### Objectives

a) Create a twitter streaming class to connect to twitter using the auth credentials

b) Create a listening class to bind onto same host and port

c) Perform the word count on it

### Approach

Binding a stream using " s.bind((host, port))". Establish the connection "c, addr = s.accept() ". Now send the data
as in "sendData(c)".

Inside on_Data() :  separate the twitter text and encode them before sending - self.client_socket.send(msg['text'].encode('utf-8'))

### Workflow

#### Twitter Streaming class 

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/TS_code.JPG)

#### Listening class and then the word count

![](https://github.com/Ruthvicp/CS5590_BigDataProgramming/raw/master/Lab/Lab4/Documentation/WC_code.JPG)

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