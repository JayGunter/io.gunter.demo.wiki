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

A RowJO class whose specified or auto-generated SQL query returns all columns from a single table can be used not only to read rows from the table, but also to insert, update and delete rows.  A RowJO field named id (or having the @Pk annotation) corresponds to the primary key of the table.  The Row superclass implements these CRUD operations along with bulk inserts, getById, and general single-table queries using a where-clause.

A RowJO is for read-only access if its SQL query performs computation, joins or aggregation, or returns only a subset of a table's columns.

To map a column to a different name, use the AS syntax in the SQL query.

## Examples

### An ad hoc query

```java
@Select(query = "select first_name, count(*) as tally from employee where id > ? group by fname")
public class EmpFnameCount extends Row<EmpFnameCount> {
	public String firstName;
	public Integer tally;
	public void action() {  // optional: for use with the SQL.run() method.
                // Row implements toString for all subclasses for easy logging/debugging
		System.out.println(this.toString()); 
	}
}

// Run the query and for each row call EmpFnameCount::action.
SQL.query(EmpFnameCount.class, getConn()).whereValues(100).run();

// Run the query and pass each row to a lambda.
SQL.query(EmpFnameCount.class, getConn()).whereValues(100).forEach((EmpFnameCount r) -> str += " " + r.count);

// Run the query and process each row in an imperative style.
EmpFnameCount row = null;
SQL<EmpFnameCount> sql = SQL.query(EmpFnameCount.class, getConn()).whereValues(100);
while (null != (row = sql.query())) {
	System.out.println("firstName = " + row.firstName);
}

```

### CRUD operations

```java
public class EmployeeRow extends Row<EmployeeRow> {
	public Integer id;
	public String firstName;
	public String lastName;
	public Integer mgrId;
	@SQL.Version
	public Integer version;
}

// Create
EmployeeRow empRow = new EmployeeRow();
empRow.firstName = "Robert";
empRow.lastName = "Smith";
empRow.save(getConn());

// Read by primary key
empRow = EmployeeRow.getById(EmployeeRow.class, 1234, getConn());
// Read by where-clause
List<EmployeeRow> emps = Row.query(getConn(), EmployeeRow.class, "first_name = ?", "Robert");

// Update
empRow.firstName = "Bob";
empRow.save(getConn());

// Delete
empRow.delete(getConn());

