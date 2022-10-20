Welcome to the sql wiki!
CREATE DATABASE databasename;

DROP DATABASE databasename;

CREATE TABLE table_name ( column1 datatype, column2 datatype, column3 datatype, .... );

DROP TABLE table_name;

INSERT INTO Customers (CustomerName, City, Country) VALUES ('Cardinal', 'Stavanger', 'Norway');

DELETE FROM table_name WHERE condition;

SELECT * FROM (SELECT column_name(s) FROM table_name ORDER BY column_name(s)) WHERE ROWNUM <= number;

SELECT column1, column2, ... FROM table_name ORDER BY column1, column2, ... ASC|DESC;

