# 1. Title: Solr and Lucene
# 2. Decription:
* Parallel Indexing: Solr and Lucene
* Solris highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites

# 3. Screenshots and important code snippets:
Step-by-Step can be found in this link below:

* https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP6
# 4. Learnings from the lesson:
## Apache Lucene
* Fast, high performance,  scalable  search/IR  library
* Open source
* Initially  developed  by Doug Cutting  (Also  author of Hadoop)
* Indexing  and Searching
* Inverted  Index  of documents
* Provides  advanced  Search options like synonyms, stopwords,  based  on similarity, proximity.

## Apache Solr
* Created by Yonik Seeley for CNET
* Enterprise Search platform for Apache Lucene
* Open source
* Highly reliable, scalable, fault tolerant
* Support distributed Indexing (SolrCloud), Replication, and load balanced querying

# 5. Limitations:
Solr field name policy applies to the indexed field names
* Every field must have a name.
* Field names must consist of alphanumeric or underscore characters only.
* Fields cannot start with a digit.
* Names with both leading and trailing underscores (for example, _version_) are reserved.

# 6. References
* Lecture: https://umkc.app.box.com/s/1jti66iilgt1xoawp4jzjvb4ks0k2p91
* Lesson Plan: https://umkc.app.box.com/s/s6uma9ygb9qgb3l2y0jep6z4xi3mhmeo
* https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html
* https://docs.datastax.com/en/dse/5.1/dse-dev/datastax_enterprise/search/searchSolrLuceneLimitations.html