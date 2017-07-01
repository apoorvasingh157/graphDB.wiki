# Getting started
When you will start using graphDB for the first time you need to setup the tables in your MySQL database for the same. To do that initial work for you, we have created a function called `setupTables($conn)` which creates all the tables if they don't already exist in the database.

```php
require "graphDB.php";

function setupTables($conn) {
...
}
```

This function sets up the required tables in the selected database. A mysqli connection object should be passed to the function with the database already selected. For example,

```php
require "graphDB.php";

$conn = mysqli_connect("localhost","root","pass","MyDB");
$out = setupTables($conn);

if($out=="ok") {
    echo "Tables created successfully.";
}
else {
    echo "Error in creating tables.";
}
```


# Library Reference

Here is the list of all functions present in this library.

## setupTables($conn)
This function creates all the tables required for storing graph data.

**Parameters**
* $conn - A mysqli connection object with the database already selected.

**Returns**
* A string "ok" if the tables were created successfully.
* In case of an error it returns an array which looks like `{"graphdb_entites":"error string", "graphdb_relations":error string", "graphdb_props":"error string"}`. For eg. If there an error in creating "graphdb_relations" table then the error string would look like `{"graphdb_entites":"","graphdb_realtions":"error string","graphdb_props":""}`.

## createNewEntity($conn,$name)
This function creates all the tables required for storing graph data.

**Parameters**
* $conn - A mysqli connection object with the database already selected.
* $name - Name of the entity

**Returns**
* A string "ok" if the tables were created successfully.
* In case of an error it returns the error string.
