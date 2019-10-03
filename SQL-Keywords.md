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
* **FULL JOIN**   
Return all rows when there's a match in either left or right. The overlap won't be duplicate.   
* **LEFT JOIN**  
The LEFT JOIN keyword returns **all** records from the **left** table (table1), and the **matched** records from the **right** table (table2). The result is NULL from the right side, if there is no match.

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
### Database
* **Primary Key**  
The PRIMARY KEY constraint **uniquely identifies** each record in a table. Primary keys must contain UNIQUE values, and **cannot contain NULL** values. A table can have only ONE primary key; and in the table, this primary key can consist of single or multiple columns (fields).   

