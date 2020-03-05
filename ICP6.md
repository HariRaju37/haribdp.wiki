ICP6:

ICP6 is about learning Solr and querying in solr UI.

steps:
Question 1:

Genarate an instance directory using below command:
solrctl instancedir--generate /tmp/files

Create instance directory in /tmp/films
solrctl instancedir--create films /tmp/films

Create collection called "films"
solrctl collection --create films
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Create_Movies_Collection.png)

Now open solr and see for the newly created collection.
Now click on document and copy movies dataset data and click on submit document.
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Document_Upload.png)

Execute below queries in the field q
i.name:Accepted
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query1.png)

name:"45" AND directed_by:"Gary Lennon"
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query2.png)

iii. name:Love*
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query3.png)

iv.name:"Dirty"~9
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query4.png)

v. (name:Dirty OR name:Deed)^1.5 (genre:Black OR genre:Drama)
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query5.png)

vi. name:"Dirty Deeds"
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Movies_Query6.png)

Question 2:

Genarate an instance directory using below command:
solrctl instancedir--generate /books/book_dir

Create instance directory in /tmp/films
solrctl instancedir--create books /books/book_dir

Create collection called "films"
solrctl collection --create books_collection

Execute below queries
i. To restrict number of records put the 2 value in rows field In row field 5
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Books_Query1.png)

ii. In q field
genre_s:fantasy
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Books_Query2.png)

iii. In q field put :
In rows field put 0
Tick on facet
In facet_field put author
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Books_Query3.png)

iv. In q field put author:"George R.R. Martin" AND inStock:"true"
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Books_Query4.png)

v. In q field put price:[6.99 TO 7.99]
![](https://github.com/HariRaju37/haribdp/blob/master/ICP_6/Documentation/Books_Query5.png)

