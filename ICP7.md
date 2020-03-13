## INTRODUCTION

**ICP7 is all about learning cassandra.**
**It is an open source Data Management system that has the ability to handle very vast data and the data can be distributed over the servers.**

Steps:

1. In cassandra, first create a key space with the name "test" using below command:
   CREATE KEYSPACE test WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3}

2. Then execute the below command to enter into the test key space using below command
   use test;

3. Now create a table called "emp1" using below command:
   create table emp1(employee_id int primary key,department text,lastname text,years_with_company int,hiredate 
   date,jobtitle text,salary int,managerid int);

4. Verify if the table is created properly.
   select * from emp1;

5. Now load the csv file data into the emp1 table using below command:
   copy emp1 (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 
  'C:\Users\jagad\Downloads\employee_entries (1).csv' with delimiter='|' and HEADER=true;

6. Verify if the data from csv has been loaded to the table properly by checking the records.
   select * from emp1;

**Question 1: List the empID,ename,jobtitle,and hiredate of employee from the employee table.**

Query:
select * from emp1;
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/query%201.png)


**Question 2: List the name,salary of the employees who are clerks.**

Query:
select lastname,salary from emp1 where jobtitle='manager' allow filtering;
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/query%202.png)


**Question 3:List the name,job,salary of every employee joined on ‘february18,2000’,**

Query:
select name,jobtitle,salary from emp1 where hiredate='1999-06-11';
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/query%203.png)


**Question 4: List name and annual salary of all the employees.**

Query:
select lastname,salary from emp1;
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/query%204.png)

**Question 5: Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.**

Query:
select lastname,salary,managerid from emp1 where salary=45000 allow filtering;
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/query%205.png)

**Bonus question:**

Firstly create a custom index for the column lastname in the table emp1 using below command:

CREATE CUSTOM INDEX lastname_idx ON emp1 (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'CONTAINS', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

Now change the value of enable_user_defined_function value to true in casandra.yaml file

After changing the value, create a user defined function called len using below command:

CREATE FUNCTION IF NOT EXISTS len (input text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return input.length();';

Now run the below query:
select len(lastname) from emp1 where lastname like 'G%';
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_7/Documentation/bonus.png)
