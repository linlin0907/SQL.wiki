### SQL
SQL, which stands for Structured Query Language, is a language for interacting with data stored in something called a relational database

### Keywords  
* **LIKE**
```SQL
SELECT name
FROM companies
WHERE name LIKE 'Data%';
```
```SQL
SELECT name
FROM companies
WHERE name LIKE 'DataC_mp';
```
* **COUNT**  
COUNT(*) tell you how many rows in the table. If wanna count the number of non-missing value in a column. Use COUNT(column).    
* **UPPER**,**LOWER**
* **INNER JOIN**  
The results of INNER JOIN returns the matched value of left table and right table. With INNER JOIN we look for matches in the right table corresponding to all entries in the key field in the left table.   
```SQL
FROM left
INNER JOIN right
ON left.name = right.name;
```
INNER JOIN could be used for achieve SELF JOIN. compare by the tabled itself.
* **FULL JOIN**   
Return all rows when there's a match in either left or right. The overlap won't be duplicate.   
* **LEFT JOIN**  
The LEFT JOIN keyword returns **all** records from the **left** table (table1), and the **matched** records from the **right** table (table2). The result is NULL from the right side, if there is no match.   
A LEFT JOIN B keep all A.

* **LIMIT**   
Specifies the number of records to return in the result set.
```SQL
SELECT *
FROM people
LIMIT 10;
```
* **OFFSET**   
The SQL query below says "return only 10 records, start on record 16 (OFFSET 15)":
```SQL
SELECT * FROM Orders LIMIT 10 OFFSET 15
```
OR
```SQL
SELECT * FROM Orders LIMIT 15, 10
```

* **CASE**   
CASE is SQL version of If this then that. Contains WHEN,THEN, ELSE statements, and finished with END.
```SQL
SELECT
CASE WHEN THEN
WHEN THEN
ELSE  END AS  
```   
```SQL
SELECT 
	season,
    date,
	home_goal,
	away_goal
FROM matches_italy
WHERE 
-- Exclude games not won by Bologna
	CASE WHEN hometeam_id = 9857 AND home_goal > away_goal THEN 'Bologna Win'
		WHEN awayteam_id = 9857 AND away_goal < home_goal THEN 'Bologna Win' 
		END IS NOT NULL;
```
* **INTO**   
Using for creating table.   
```SQL
SELECT name, continent, code, surface_area,
    CASE WHEN surface_area > 2000000
            THEN 'large'
       WHEN surface_area > 350000
            THEN 'medium'
       ELSE 'small' END
       AS geosize_group
INTO countries_plus
FROM countries;
```
* **CTE**   
Common Table Expressions. Declare a table first using WITH.
```SQL
WITH s AS(
  SELECT col1,col2
  FROM table)
```   
If there are multiple subqueries. You can just list them. With comma between each CTE, and no comma after last one.   
```SQL
WITH s1 AS(
   ... ),
s2 AS(
   ... )
```
Pros of CTEs:    
* CTE executed once and then stored in memory. Improves query performance.  
* Improve organization of queries.   
* Referencing other CTEs.   
* Referencing itself(SELF JOIN)   
  
* **WINDOW FUNCTION**   
* Window function processed after every part of query except order by.   
  * Uses information in the result set rather than the database directly.    
```SQL
SELECT 
    id,
    RANK() OVER(ORDER BY home_goal) AS rank
FROM match;
``` 
**PARTITION**   
A PARTITION allows you to calculate separate values for different categories established in a partition.   
### Database
* **Primary Key**  
The PRIMARY KEY constraint **uniquely identifies** each record in a table. Primary keys must contain UNIQUE values, and **cannot contain NULL** values. A table can have only ONE primary key; and in the table, this primary key can consist of single or multiple columns (fields).   

