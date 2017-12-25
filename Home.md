# RowJO

The RowJO project simplifies making ad hoc SQL queries from Java code.

## RowJO vs Hibernate

Hibernate requires columns be extracted from result sets using strings.

A RowJO class maps its fields to table columns automatically.
A RowJO instance is a row of data, already encapsulated.  The aim is to minimize boilerplate.

## RowJO vs POJO

A RowJO object is a POJO (plain old Java object) whose fields correspond to columns returned by a SQL query.
The SQL query can be specified with an @Select annotation on the RowJO class.

When no SQL query is specified, 
one is auto-generated (e.g. SELECT FIRST_NAME FROM PERSON) by converting each RowJO field name (e.g. firstName) from camel-case to underscored, and similarly converting the RowJO class name (e.g. PersonRow) to the database table name.     

RowJO classes whose specified or generated SQL query returns all columns from a single table can be used not only to read rows from the table, but also to insert, update and delete rows.  A RowJO field named id (or having the @Pk annotation) corresponds to the primary key of the table.  These functions, bulk inserts and getById are implemented by the Row superclass.

A RowJO is for reading data only if its SQL query performs computation, joins or aggregation, or returns only a subset of a table's columns.

To map a column to a different name, use the AS syntax in the SQL query.