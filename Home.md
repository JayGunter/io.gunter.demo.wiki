# RowJO

The RowJO project simplifies making ad hoc SQL queries from Java code.

Other approaches (e.g. Hibernate) address the problem of mapping tables to Java classes.
But individual web pages often require specific data best retrieved by joining tables in novel ways.
The RowJO approach is 
a code-efficient means of retrieving rows from such queries and encapsulating that row data into a data object.

## RowJO vs POJO

A RowJO object is a POJO (plain old Java object) whose fields correspond to columns returned by a SQL query.
The SQL query can be specified using an @Select annotation on the RowJO Class.  

When no SQL query is specified, 
one is auto-generated:   by assuming the RowJO field names map to columns in a table whose name matches that of the RowJO class.  In this case, the RowJO can not only represent a queried row from the table, but also to update, delete or insert a new row.  To do so, the RowJO assumes a field named id (or having the @Pk annotation) corresponds to the primary key of the table.