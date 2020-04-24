## Introduction:

This ICP I am doing the assignment using Graph Frames and GraphX

Graph Frames represent graphs: vertices and edges

Graph Frames are based upon Spark DataFrames

GraphX is based upon RDDs

**Question1**:

Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.

**Steps:**

Created the dataframe by importing the given datasets station_data and trips data using below code

station_data_df= sqlcontext.read.format("csv").option("header","true").csv(r'C:\Users\jagad\Downloads\201508_station_data.csv') 

trips_df= sqlcontext.read.format("csv").option("header", "true").csv(r'C:\Users\jagad\Downloads\201508_trip_data.csv') 

station_data_df.show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_12/Documentation/Question%201.png)

**Question 2:**

Concatenate chunks into list & convert to DataFrame

**Steps:**

Concatenated lat and lang columns of station data using lit function which is basically for interacting with the columns.

concat = station_data_df.select(f.concat("lat",f.lit("=>"),"long")) concat.show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_12/Documentation/Question%202.png)

**Question 3**: Remove duplicates

**Steps:**

Used drop duplicants method to remove duplicates also used distinct.

station_data_df_dropduplicates = station_data_df.dropDuplicates() station_data_df_dropduplicates.show()

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_12/Documentation/Question%203.png)
