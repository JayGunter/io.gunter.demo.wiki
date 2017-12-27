# RowJO

The RowJO project simplifies making ad hoc SQL queries from Java code.  Individual web pages and business logic modules often need to perform specific queries on a database.  For ease of implementation and developer testing, such queries are often embedded in, for example, a JSP.  Because such queries are one-offs, clumsy and tedious techniques tend to prevail:  column values are stored in local variables, passing the data means methods with long parameter lists, and logging becomes an ugly game.  

RowJO can also provide the basic create, read, update and delete operations for a table.

## RowJO vs Hibernate

RowJO provides the commonly used subset of Hibernate operations.  
Hibernate uses annotations to map table columns to class fields.  RowJO assumes field names follow a conventional mapping to column names (e.g. FIRST_NAME -> firstName).  

No XML configuration is required with RowJO.
The aim is to minimize boilerplate.

## RowJO vs POJO

A RowJO is a POJO (plain old Java object) whose fields correspond to columns returned by a SQL query.
The SQL query can be specified with an @Select annotation on the RowJO class.

When no SQL query is specified, 
one is auto-generated (e.g. SELECT FIRST_NAME FROM PERSON) by converting each RowJO field name (e.g. firstName) from camel-case to underscored, and similarly converting the RowJO class name (e.g. PersonRow) to the database table name.     

RowJO classes whose specified or auto-generated SQL query returns all columns from a single table can be used not only to read rows from the table, but also to insert, update and delete rows.  A RowJO field named id (or having the @Pk annotation) corresponds to the primary key of the table.  These functions, bulk inserts and getById are implemented by the Row superclass.

A RowJO is for read-only access if its SQL query performs computation, joins or aggregation, or returns only a subset of a table's columns.

To map a column to a different name, use the AS syntax in the SQL query.

## Examples:

### An ad hoc query

```java
@Select(query = "select first_name, count(*) as tally from employee where id > ? group by fname")
public class EmpFnameCounts extends Row<EmpFnameCounts> {
	public String firstName;
	public Integer count;
	public void action() {  // optional: for use with the SQL.run() method.
		System.out.println("row#" + rowNum + ": firstName=" + firstName + ", count: " + count);
	}
}

// Run the query and for each row call the EmpFnameCounts action.
SQL.query(EmpFnameCounts.class, getConn()).whereValues(100).run();

// Run the query and pass each row to a lambda.
String s = "";
SQL.query(EmpFnameCounts.class, getConn()).whereValues(100).forEach((EmpFnameCounts r) -> s += " " + r.count);

// Run the query and process each row in an imperative style.
EmpFnameCounts row = null;
SQL<EmpFnameCounts> sql = SQL.query(EmpFnameCounts.class, getConn()).whereValues(100);
while (null != (row = sql.query())) {
	System.out.println("firstName = " + row.firstName);
}

```

### CRUD operations