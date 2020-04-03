# **Topic: Apache Spark**

Implementing Merge Sort Algorithm

Implementing Depth First Sort Algorithm

## **Merge Sort**

Merge Sort is a Divide and Conquer algorithm
It divides input array into two halves, calls itself for the two halves and then merges the two sorted halves
The merge () function is used for merging two halves
The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one

**Code explanation:**

Wrote a method called merge Sort with a list input parameter(List(7,1,90,3,5,8)).

The merge Sort method takes the middle index number by dividing the input list length with 2.

If the middle number is zero then it returns the same input list.

If the middle number is not zero, it splits the the input list exactly at the middle number.

After split, the input list will become two lists namely left,right and the merge Sort method will be again called with the two split lists and this this process goes on till the elements in array becomes one(recursive function).

After that, a method with the name "merge" will be called where it checks for the each number with the greater or lesser with other number and then merge into a single list.

**Output:**

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_9/Documentation/Merge%20sort.png)

# Depth First Sorting:

The depth-first algorithm sticks with one path, following that path down a graph structure until it ends. The breadth-first search approach, however, evaluates all the possible paths from a given node equally, checking all potential vertices from one node together, and comparing them simultaneously.

**Code explanation:**

Input taken

1 -> List(7,9), 7 -> List(1,8),8 -> List(7,9), 9 -> List(1,8)

The above input as a graph is

1-----7 | | 9-----8

Here, 1 has a path with 7 and 9, 7 has a path with 1 and 8, 8 has path with 7 and 9 also 9 has path with 1 and 8.

**Code explanation:**

Passed input graph and a start vertex 1 to a method named DFS.
In the DFS method, one more method will get called DFS0 with the start vertex 1 and the List visited(on the first call visited value will be null).
In this method,it will check for the vertex visited and if it is visited it will get the next neighbor vertex which is not visited.
The same DFS0 will be called(recursive function) for all the vertex and get the final list with all the values.
Finally the method output will be reversed which is the required output.

Output:

![](https://github.com/HariRaju37/haribdp/blob/master/ICP_9/Documentation/Depth%20First.png)