ICP4 is about leaning Hive and querying data using hive.

Question 1:

Create a table called petrol using given dataset and List all distributors who have this difference, along with the year and the difference which they have in that year.

Steps:

1.Enter into hive by using command "hive".

2.Create database called hivedb in hive using below command:

create database hivedb;

3.After creating the database we need to use the same for creating the table by using below command:

use hivedb;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_1.png)

4.Create a table called petrol using the below command:
create table petrol (distributer_idSTRING,distributer_nameSTRING,amt_INSTRING,amy_OUTSTRING,vol_ININT,vol_OUTINT,yearINT) row format delimited fields terminated by ‘,’ stored as textfile;

5.Load the petrol.txt into the newly created table petrol using following command:
load data local inpath‘/home/cloudera/Downloads/petrol.txt’ into table petrol;

6.Query the petrol table to check the data has been loaded into table using below command:
select * from petrol;


![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_1_2.png)

7. To find out distributors who have this difference, along with the year and the difference greater than 300 which they have in that year,
execute below query:
select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>300;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_1_3.png)

Question 2:

Which country got medals for Shooting, year wise classification in olympicsnew table:

Steps:

1.Create a table called olympicsnew using below command:
create table olympicnew(atheleteSTRING,ageINT,countrySTRING,yearSTRING,closingSTRING,sportSTRING,goldINT,silverINT,bronzeINT,totalINT) row format delimited fields terminated by ‘\t’ stored as textfile;

2.Load the olympics.txt file data into olympicsnew table using following command:
load data local inpath‘/home/acadgild/Downloads/olympic_data.csv’ into table olympic;

3.Check if the data has loaded properly or not using below command:
select * from olympicsnew;

4.Now to find out which country got models for shooting year wise classification, run the below query:
select * from olympicnew where sport='Shooting' order by country group by year limit 10;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP_2_2.png)

Question 3:

i. Create 3 tables called movies, ratings and users. Load the data into tables.

Steps:

1.Create a table called moviesnew using below command:
create table moviesnew(id int, title string,genre string) > row format delimited > fields terminated by ',' > stored as textfile;

2.Load the movies.csv file data into moviesnew table:
load data local inpath '/home/cloudera/Downloads/movies.csv' into table moviesnew

3.Create a table with name ratings using below command:
create table ratings(userid int,id int,rating int,timestamp string)
row format delimited > fields terminated by ',' > stored as textfile;

4.Load the ratings.csv file data into ratings table:
load data local inpath '/home/cloudera/Downloads/ratings.csv' into table ratings

5.Create a table with name users using below command:
create table users(userid int,gender string,id int,ratingsgiven int,zip string) > row format delimited > fields terminated by ',' > stored as textfile;

6.Load users.txt file data into users table using below command:
load data local inpath '/home/cloudera/Downloads/users.txt' into table users;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_3_1.png)

ii. List all movies with genre of movie is “Action” and “Drama”

Steps:
1 . Run the below query to find out the movies belongs to both Action and Drama genre:
select *from moviesnew where genre like '%Drama%' and genre like '%Action%';

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_3_2.png)

iii. List movie ids of all movies with rating equal to 5.

Steps:

1.Run the below query to find out movie ids with ratings equals to 5:
select m.id,r.rating from moviesnew m join ratings r on (m.id=r.id) where r.rating = 5.0;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_3_3.png)

iv. Find top 11 average rated "Action" movies with descending order of rating.

Steps:

Run the below query:
select m.title,avg(r.rating) as x from moviesnew m join ratings r on (m.id=r.id) where m.genre like '%Action%' group by m.title order by x desc limit 11;

![](https://github.com/HariRaju37/haribdp/blob/master/ICP4/Documentation/ICP4_Q_3_4.png)


