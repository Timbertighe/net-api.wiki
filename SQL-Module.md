# SQL Module
## Structure
    SQL-related files are in the SQL folder
    The sql.py file is the core of this module, with the SqlServer class
    Additional SQL scripts are in this folder to create tables
    The SQL module relies on pyodbc

## Using the Module
### Import
    Start by importing the SqlServer class
    This class supports the 'with' statement

```python
from SQL import SqlServer
```

### Methods
    The class has four main methods for interacting with SQL:
    * add - Add a new record to a database
    * read - Read entries from a database
    * update - Update a record in a database
    * delete - Delete an entire record from the database

    This function supports the 'with' statement
    All calls need to pass:
    * server - The SQL server name
    * db - The database name
    * table - The table name

### Add
    The add() method requires passing a list of fields and their values. These represent columns in the table.
    These are passed in a dictionary.

```python
FIELDS = {
    "site_id": "acde070d-8c4c-4f0d-9d8a-162843c10333",
    "site_name": "Warehouse"
}

with SqlServer(server=SQL_SERVER, db=DATABASE, table=TABLE_NAME) as my_sql:
    my_sql.add(fields=FIELDS)
```

### Read
    The read() method requires passing a field (SQL column) and the value in that field.
    Set the 'field' and 'value' to empty strings to return all entries in the table
    The SQL server will find all matching records and return them.

```python
with SqlServer(server=SQL_SERVER, db=DATABASE, table=TABLE_NAME) as my_sql:
    output = my_sql.read(field='id', value=FIELDS['id'])
    if output:
        print(output)
```

### Update
    The update() method requires passing a field (SQL column) and the value in that field. This is how SQL knows which record to update.
    A body (dictionary) is also passed, containing the values to update in the record.
    The field/value should match only one value, to avoid updating multiple records at once.

```python
with SqlServer(server=SQL_SERVER, db=DATABASE, table=TABLE_NAME) as my_sql:
    my_sql.update(field='id', value=FIELDS['id'], body=FIELDS)
```

### Delete
    The delete() method requires passing a field (SQL column) and the value in that field. 
    SQL will delete the matching record.

```python
with SqlServer(server=SQL_SERVER, db=DATABASE, table=TABLE_NAME) as my_sql:
    my_sql.delete(field='id', value=FIELDS['id'])
```


***

## Using Table Scripts
    There are additional Python scripts in the SQL directory.
    These scripts create tables in the SQL server. These should just be run from this directory.
