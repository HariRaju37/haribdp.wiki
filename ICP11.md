# Objective

* To do spark streaming using Log File Generator

* To do spark streaming for TCP Socket

### **Apache Spark Streaming**

Spark Streaming is done using log file generator

Spark Streaming is done by receiving from a data server listening on a TCP socket

Spark Streaming is an extension of the core Spark API

It enables scalable, high-throughput, fault-tolerant stream processing of live data streams

Spark Streaming provides a high-level abstraction called discretized stream or DStream

It represents a continuous stream of data.

**Question 1:**

Spark Streaming using log file generator.

**steps:**

1.Taken a text file called lorem.txt to generate log files.

2.Ran the file file.py which generated log files.

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/1-1.png)

3.Simultaneously ran the file streaming.py which takes the generated log files and split the each line with delmiter space then map with each word which got by splitting with space with the key 1.

Assume if the line is "Hi Hello Hi" the map method will make it (Hi,1) (Hello,1) (Hi,1)

After mappring, redcuceByKey takes the all keys in the above example(Hi,Hello,Hi) and combines each word with the keys(1,1,1) then sums the keys.

Hence the output will be (Hi,2),(Hello,1)

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/1-2.png)

**Question 2:**

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

**steps:**

1.This question is like the first question but the input will be taken from nc socket.

2.Entered into nc in the port number 8086 with the command nc -l -p 8089

3.Now in the port wrote a text "Hi How are you are where are you"

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/2-1.png)

4.Now wrote a program in the file socketProgram which takes the text 8089 protocal and count the frequency of each word as explained in the question1 3rd step.

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/2-2.png)

### Bonus question:

Spark Streaming for Character Frequency

**steps:**

1.Entered into nc in the port number 8086 with the command nc -l -p 8089

2.Now in the port wrote a text "Hi this is letter frequency program"

2.Simultaneously ran the file LetterFrequency.py which takes the input from nc server and split the each line with delimiter space then map with each word which got by splitting with space with the key length of the word.
After mapping, reduced with the key which is nothing but length of the word and grouped the corresponding values with , separated.

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/Bonus.png)

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_11/Documentation/Bonus1.png)

