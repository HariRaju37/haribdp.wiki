# **Topic: Working with Data Frame and SQL**

**Import the dataset and create data frames directly on import.**

### **Part 1:**

**1. Import the dataset and create data framesdirectly on import.**

Import csv from pyspark.sql import SparkSession import pyspark.sql.functions as f

spark = SparkSession
.builder
.appName("Python Spark SQL basic example")
.getOrCreate()

df = spark.read.csv(r"C:\Users\Hari\Downloads\survey.csv",header=True)

**2.Save data to file.**
df.write.option("header", "true").csv("spark_survey3.csv")

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_10/Documentation/Question%202.png)

**3.Check for Duplicate records in the dataset.**
print(df.dropDuplicates().count())

df.groupBy(df.columns)
.count()
.where(f.col('count') > 1)
.select(f.sum('count'))
.show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_10/Documentation/Question%203.png)

**4.Apply Union operation on the dataset and order the output by CountryName alphabetically.**

spark.sql("select * from Survey where Gender = 'Male' or Gender = 'M' or Gender='male'").createTempView("Table_Male") spark.sql("select * from Survey where Gender = 'Female' or Gender = 'female'").createTempView("Table_Female") spark.sql("select * from Table_Male union select * from Table_Female order by Country").show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_10/Documentation/Question%204.png)

**5. Use Groupby Query based ontreatment.**
spark.sql("select treatment,count(*) as count from Survey group by treatment").show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_10/Documentation/Question%205.png)


