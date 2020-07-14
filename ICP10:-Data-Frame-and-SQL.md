# 1.Title: 
Data Frame and SQL
# 2. Description: 
* Distributed Collection of Data
# 3. Screenshots and important code snippets:
Source code can be found at: https://github.com/uyendang/CS5590---Big-Data-Programming/tree/master/ICP10
## Part – 1
* 1. Import the dataset and create data framesdirectly on import.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_1.PNG)
* 2. Save data to file.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_2a.PNG)
And here is the file that is saved:
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_2b.PNG)
* 3. Check for Duplicate records in the dataset.
As you can see, the number records equal the number of distinct records, so there isn't any duplication.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_3.PNG)
* 4. Apply Union operation on the dataset and order the output by CountryName alphabetically. 
(I union male and female column in order of CountryName) 
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_4.PNG)
* 5. Use Groupby Query based on treatment
In "treatment" columm, I counted the number of yes/no.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART1_5.PNG)
## Part – 2 
* 1. Apply the basic queries related to Joins and aggregate functions (at least 2). (I inner join female and male who have the same country).
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART2_1aa.PNG)
I calculated the mean of age group by country name.
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART2_1b.PNG)
* 2. Write a query to fetch 13th Row in the dataset. 
![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART2_2.PNG)![](https://github.com/uyendang/CS5590---Big-Data-Programming/blob/master/ICP10/Screenshots/PART2_2+.PNG)
# 4. Learnings from the lesson:
* What is Data Frame, construct a Data Frame, how to use Data Frame.
* Spark SQL

# 5. Limitations:
* No file management system
* Latency
* Iterative Processing
* Expensive

# 6. References
* Lecture: https://umkc.app.box.com/s/sr1bqrc85odp3cdyui5wxmz333ia72dp
* Lesson Plan: https://umkc.app.box.com/s/z6nd8cd4q0k9re2c6a2nwpt7ad7q64v8
