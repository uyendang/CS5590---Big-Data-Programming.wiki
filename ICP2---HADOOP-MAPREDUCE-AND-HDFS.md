# 1.Title: 
Hadoop MapReduce and Hadoop Distributed File System (HDFS)
# 2. Description: 
In this lesson, we are going to discuss about Hadoop MapReduce and Hadoop Distributed File System (HDFS)
# 3. Screenshots and important code snippets:
* Step-by-Step can be found in this link below:
* https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP2
# 4. Learnings from the lesson:
## Hadoop
* Apache Hadoop is a software framework that supports data-intensive distributed applications under a free license
* It enables applications to work with thousands of computational independent computers and petabytes of data
* Open Source Implementation of MapReduce by Apache Software Foundation.
* Created by Doug Cutting. 
* Derived from Google's Map Reduce and Google File System (GFS)papers.
## Hadoop Architecture
### Hadoop Map Reduce 
* Single master node, many worker nodes
* Client submits a job to masternode
* Master splits each job in to tasks (MapReduce), and assigns tasks to worker nodes
### Hadoop Distributed File System (HDFS)
* Single name node, many data nodes
* Files stored as large, fixed-size (e.g.64MB) blocks
* HDFS typically holds map input and reduce output
## HDFS
* Data is distributed and replicated over multiple machines.
* Files are not stored in contiguously on servers broken up into blocks.
* Designed for large files (large means GB or TB)
* Block Oriented
* Linux Style commands (eg. ls, cp, mkdir, mv)
## Use Case
Word Count

# 5. Limitations:
* No high level language like SQL in DBMS
* No schema and no index
* Low efficiency
* Very young(since2004) compared to over 40 years of DBMS
# 6. References
* Lecture: https://umkc.app.box.com/s/ld54b5zpdq92oufzqxpc1pt9ktpzwghv
* Lesson Plan: https://umkc.app.box.com/s/1rrlhhoyqeeslurdpm37yxm8z62y3kg8






