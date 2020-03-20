## Introduction:
ICP8 is all about learning spark and scala with word count and secondary programs.

### Question 1:

**Word count program with implementation of two actions and two transformations.**

1 .Source folder of ICP 8 contains the file called "WordCount.scala" which has the code for word count as shown in below.

2. The code consists two actions named "map" and "flatMap" as shown in below.

3. This code also consists of two transformations namely count() and top().

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/Word%20count%20program.png)

Following are the outputs of the word count program:

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/WordCount%20output.png)

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/Word%20count%20action%201%20output.png)

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/Word%20count%20action%202%20output.png)

## Question 2:

****Secondary sort:****

Code for the secondary sort can be seen in ICP 8 folder file "secondarysort.scala"

First split the input dataset with ',' and frame it as a required format using map function.

Now using groupByKey and map values with the temperature and convert it into array then sort it.

Used hash HashPartitioner and made 2 partitions.

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/Secondary%20sort%20code.png)

Output

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_8/Documentation/Secondary%20sort%20output.png)
