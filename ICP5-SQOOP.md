# 1.Title: 
Sqoop
# 2. Description: 
Hadoop and SQL Transfer Tool -Sqoop:
# 3. Screenshots and important code snippets:
* Step-byStep can be found in this link below:
* https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP5
# 4. Learnings from the lesson:
 ## What is Sqoop:
 * Designed for efficiently transferring bulk data between Hadoop and structured data stores such as relational databases
 * Sqoop imports data from external structured databases into HDFS or related data stores like Hive
 * Sqoop can also used to export from Hadoop to external structured databases
 * Sqoop works with relational databases such as : Teradata, Oracle, MySQL,
 * PostgreSQL and etc..
##  Why Sqoop:
 * Many organizations deploy Hadoop to analyze vast stream of information
 * When Big Data storages and analyzers of the Hadoop ecosystem came into picture
 * We need some tool to import and export from big data storages to external world
 * Here, Sqoop occupies a place in the Hadoop ecosystem to provide feasible interaction between relational database server and Hadoop’s HDFS
 ## Relation with Hadoop
 * Hadoop is great for storing massive data in terms of volume using HDFS
 * It provides scalable processing environment for structured and unstructured data
 * But’s it is batch-oriented processing thus not suitable for interactive query applications
 * Sqoop act like ETL tool used to copy data between HDFS and SQL databases
 ## Who uses
 * Online Marketer Coupons.com uses Sqoop to exchange data between Hadoop and IBM Netezza data warehouse
 * They are querying the structure data and pipes the results to Hadoop
 * Education company The Apollo group also uses the software to inject the results from Hadoop jobs back to relational databases
 ## Use cases
 * Data transfer from and to MySQL to HDFS and Hive
# 5. Limitations:
* Inefficient and less performant by using JDBS connection.
* Time consuming in map-reduce jobs
* If data is heavy, it could put pressure on the data store.
# 6. References
* Lecture: https://umkc.app.box.com/s/qqvm7xtajoqx3hqnrga87o8lbj446ns8
* Lesson Plan: https://umkc.app.box.com/s/s0ks4vj80c1emckty607vjab0m4mouca
* Research: https://www.oreilly.com/library/view/data-lake-for/9781787281349/38e2abc3-fba7-48bc-bbff-19cd74558a67.xhtml



