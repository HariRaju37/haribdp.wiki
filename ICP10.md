# **Topic: Working with Data Frame and SQL**

**Import the dataset and create data frames directly on import.**

Part 1:

1.Import the dataset and create data framesdirectly on import.

Import csv from pyspark.sql import SparkSession import pyspark.sql.functions as f

spark = SparkSession
.builder
.appName("Python Spark SQL basic example")
.getOrCreate()

df = spark.read.csv(r"C:\Users\jagad\Downloads\survey.csv",header=True)

Save data to file.
df.write.option("header", "true").csv("spark_survey3.csv")

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_10/Documentation/Question%202.png)
