#Assignment 3

##Week 3 - True Crime

Due Tuesday by 11:59pm  

Points 12  

Submitting a website url


This weekend we will perform crime data analysis. Download this filePreview the documentView in a new window (should be ~75k) to your working folder as a .js file and include into your HTML page. It will create an array called 'crime_stats' with information from Seattle police reports in 2013. Each array item (row) corresponds to a crime report for a particular police beat and crime type, with the following data in a sub-array (columns) that can be accessed by index number:

0 = report month (number)

1 = reporting precinct

2 = crime type

3 = number of incidents

Syntax for getting the crime type for the 2nd report would look like this:

crime_stats[1][2];

Using this array and your new knowledge of loops, answer the following questions:

-    How many total burglaries were reported in 2013? 
-    Which precinct had the most burglaries in 2013?
-    What was the average number of burglaries per precinct?
-    In which month were the fewest assaults reported?

NOTE:

-    Because the number of crimes in a report can be > 1, the total number of crimes may be greater than the number of reports,
-    Months in the reports are 1-based. For example, 1 = January, 12 = December.
-    In class we used a 'helper' array to keep track of counts by month. That array was 0-based (0 = January, 11 = December)
-    In class we walked through a starter template. I've uploaded my copy to https://github.com/brendenwest/web150-w16/tree/master/assignment-3 (Links to an external site.)
 