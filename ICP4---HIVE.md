# 1.Title: 
Hive
# 2. Description: 
* Hadoop Dependent Query Based NoSQL Database Hive
* Hive is a data warehousing system to store structured data on Hadoop file system and provides an easy query these data by execution Hadoop MapReduce plans. In this exercise we will learn basics of Hive QL.
# 3. Screenshots and important code snippets:
* Step-byStep can be found in this link below:
* https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP4
# 4. Learnings from the lesson:
## What is Hive
* A data  warehousing system to store structured data on Hadoop  file system
* Provide  an easy query these data by execution Hadoop  MapReduce  plans
* Make the unstructured data looks like tables regardless  how it really lay out
* SQL based  query can be directly against these tablesGenerate specify execution  plan for this query
## Hive Architecture
* Metastore: stores system catalog
* Driver: manages life cycle of HiveQLquery as it moves thru’ HIVE; also manages session handle and session statistics
* Query compiler: Compiles HiveQLinto a directed acyclic graph of map/reduce tasks
* Execution engines: The component executes the tasks in proper dependency order; interacts with Hadoop
* HiveServer: provides Thrift interface and JDBC/ODBC for integrating other applications.
* Client components: CLI, web interface, jdbc/odbcintefaceExtensibility interface include SerDe, User Defined Functions and User Defined Aggregate Function.
## Use Cases
* Log processing: Daily  Report, User Activity  Measurement
* Data/Text mining: Machine learning (Training Data)
* Business intelligence: Advertising Delivery, Spam Detection
# 5. Limitations:
* No easy way to append data
* Files in HDFS are immutable

# 6. References
* Lecture: https://umkc.app.box.com/s/tnh9hy58qz83sverj0zwuew80rl2xd3v
* Lesson Plan: https://umkc.app.box.com/s/dsk1yen0a3m27edtgcl3gxkfpxj0fa2s



