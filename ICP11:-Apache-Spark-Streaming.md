# 1.Title: 
Apache Spark Streaming
# 2. Description: 
* Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams.
* Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.
# 3. Screenshots and important code snippets:
* Source code can be found at: https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP11
* YouTube link: https://www.youtube.com/watch?v=CFZ_7TshiH0&feature=youtu.be
## **a. Spark Streaming using Log File Generator:**
* file.py --- Log files are generated
![Log files are generated](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP11/Screenshots/Part1-Create%20log%20files.PNG)
* streaming.py --- Spark streaming each log file.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP11/Screenshots/Part1-Streaming.PNG)

## b. Spark Streaming for TCP Socket

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP11/Screenshots/Part2-Streaming.PNG)
# 4. Learnings from the lesson:
* Data Streaming Technology
* Spark Streaming Features: scaling, speed, fault tolerance, integration, business analysis.
* Discretized Stream and checkpoints.
# 5. Limitations:
* No file management system
* No real-time data processing
* Latency
* The lesser number of Algorithms
* Iterative Processing
* Expensive
# 6. References
* Lecture: https://umkc.app.box.com/s/snzeyjx1j14knxv98ph1ym8v43cwnrp0
* Lesson Plan: https://umkc.app.box.com/s/oc18wsv7z1vvzwa9m4ggvmi2at99h3nh
* Source Code: https://umkc.box.com/s/l1gzvfu8g046yknr35fl61czkagphupf (Links to an external site.) 