# RowJO

The RowJO project simplifies making ad hoc SQL queries from Java.  It minimizes the code required to describe a SQL query and enables a functional programming approach to executing the query and processing the returned rows of data. 

Individual web pages and business logic modules often need to perform _unique_ queries on a database to retrieve the data to be displayed and operated upon.

As the number of queries goes up, developers look for shortcuts in making them.  Rather than creating a data class
to hold the values in a row, local variables will be used to hold column values.  Passing these values to supporting functions/methods results in methods with many parameters, reducing readability and maintainability.  Logging becomes a game of assembling values into a readable message.

RowJO is an effort to increase developer (and maintainer) velocity by making it easier to query a database and store resulting rows as objects, and process those rows in a functional programming style.  Application code becomes smaller and more maintainable.  

RowJO can also provide the basic create, read, update and delete operations for a table.

## RowJO vs Hibernate

RowJOs provide the commonly used subset of Hibernate operations, and are designed for ad hoc queries.  
RowJOs are not meant to model object relationships.

Hibernate uses annotations to map table columns to class fields.  RowJO assumes field names follow a conventional mapping to column names (e.g. FIRST_NAME -> firstName).  

No XML configuration is required with RowJO.
The aim is to minimize boilerplate.

## RowJO vs POJO

Every RowJO class extends the `Row` base class, and so are not technically POJOs.
Also, RowJOs typically do not implement a default constructor nor implement Serializable.  
They are simple data structures with an optional `action` method.  The `action` can be used to alter field values based on business logic or submit the row for display on a web page or otherwise process the data.
If getters/setters are desired for the fields, I recommend [Lombok](https://projectlombok.org/). 

A RowJOs fields correspond to columns returned by a SQL query.
The SQL query can be specified with an `@Select` annotation on the RowJO class.

When no SQL query is specified, 
one is auto-generated (e.g. `SELECT FIRST_NAME FROM PERSON`) by converting each RowJO field name (e.g. `firstName`) from camel-case to underscored, and similarly converting the RowJO class name (e.g. `PersonRow`) to the database table name.     

A RowJO class whose specified or auto-generated SQL query returns all columns from a single table can be used not only to read rows from the table, but also to insert, update and delete rows.  A RowJO field named `id` (or having the `@PK` annotation) corresponds to the primary key of the table.  The Row superclass implements these CRUD operations along with bulk inserts, `getById`, and general single-table queries using a where-clause.

A RowJO is for read-only access if its SQL query performs computation, joins or aggregation, or returns only a subset of a table's columns.

To map a column to a different name, use the AS syntax in the SQL query.

## Examples

### An ad hoc query

A RowJO class relies on naming convention to map query column names to Java field names.

An optional `action` method supports functional programming, expressing what is to be done with each row. 
```java
@Select("select first_name, count(*) as tally from employee where id > ? group by first_name")
public class EmpFnameCount extends Row<EmpFnameCount> {
	public String firstName;
	public Integer tally;
	public void action() {  // optional: for use with the SQL.run() method.
		System.out.println(this.toString()); 
                // Row implements toString for all subclasses for easy logging/debugging
	}
}

// Run the query and for each row call EmpFnameCount::action.
SQL.query(EmpFnameCount.class, getConn()).whereValues(100).run();
```
Queried rows can also be processed as a Java Stream using a Lambda expression.
```java
// Run the query and pass each row to a lambda.
String report = "";
SQL.query(EmpFnameCount.class, getConn()).whereValues(100)
	.forEach((EmpFnameCount row) -> report += row.firstName + ": " + row.tally + "\n");
```
In the absence of an `action`, the library simplifies the imperative programming style by handling iteration through the `ResultSet`.

```java
// Run the query and process each row in an imperative style.
EmpFnameCount row = null;
String report = "";
SQL<EmpFnameCount> sql = SQL.query(EmpFnameCount.class, getConn()).whereValues(100);
while (null != (row = sql.query())) {
	report += row.firstName + ": " + row.tally + "\n");
}
```

### CRUD operations

CRUD operations (create, read, update, delete) on a single table takes further advantage of naming convention, requiring no SQL to be specified at all.  

Every RowJO class provides the `equals`, `hashCode` and `toString` methods. 

When updating a row, the hash code taken when the row was read is compared to that of the row's current state.  Thus, `save` can be invoked upon all rows without causing needless writes to the database.

```java
public class EmployeeRow extends Row<EmployeeRow> {
	public Integer id;  // if not named 'id', use @SQL.PK annotation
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
empRow.mgrId = 987;
empRow.save(getConn());
```
Straightforward field assignment is more succinct than using a setter method, but for projects requiring getters & setters I recommend [Lombok](https://projectlombok.org/).  For RowJO classes with few fields, the `init` method is even more concise.
```java
new EmployeeRow().init("Robert", "Smith", 987).save(getConn());
```
The `Row` class provides look-up by primary key and by where-clause.
```java
// Read by primary key
empRow = EmployeeRow.getById(EmployeeRow.class, 1234, getConn());
// Read by where-clause
List<EmployeeRow> emps = Row.query(getConn(), EmployeeRow.class, "first_name = ?", "Robert");
```
An update will only write to the database if the hash code determined when the row was created/read/last-written differs from its current state.
```java
// Update (increments an @Version Integer field or updates an @Version Date field) 
empRow.firstName = "Bob";
empRow.save(getConn());
```
Any deleted row can be re-saved.
```java
empRow.delete(getConn());
...
empRow.save(getConn());
```
Bulk inserts are supported.
```java
SQL<EmployeeRow> sql = SQL.query(EmployeeRow.class, getConn());
List<EmployeeRow> emps = new ArrayList<>();
for (String name : new String[]{"Joe","Sue"}) {
	EmployeeRow emp = new EmployeeRow();
	emp.firstName = name;
	emps.add(emp);
});
sql.insert(emps);  // Multiple rows inserted in a single request to the database
```
The `Row.toString` method works for all its subclasses.
```java
// Print the inserted rows to see the 'id' field values auto-generated by the database
Stream.of(emps).forEach(emp -> log.info(emp.toString()));
```

### Support for Spark

RowJO currently handles SQL queries made through a JDBC connection.
It will be expanded to support SQL queries made through Spark.
Again, the idea is to eliminate as much boilerplate as possible.

Here is an example of a Spark query (taken from https://spark.apache.org/docs/latest/sql-programming-guide.html#datasets-and-dataframes):

```java
public static class Person implements Serializable {
  private String name;
  private int age;

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }

  public int getAge() {
    return age;
  }

  public void setAge(int age) {
    this.age = age;
  }
}

// Create an instance of a Bean class
Person person = new Person();
person.setName("Andy");
person.setAge(32);

// Encoders are created for Java beans
Encoder<Person> personEncoder = Encoders.bean(Person.class);
Dataset<Person> javaBeanDS = spark.createDataset(
  Collections.singletonList(person),
  personEncoder
);

```

The RowJO equivalent will be:
```java
public class PersonRow extends Row<PersonRow> {
    public String name;
    public Integer age;
}

new PersonRow().init("Andy", 32).save(spark);
```
