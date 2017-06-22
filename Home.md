Welcome to the graphDB wiki!

Here are the list of all the functions that are present in the file graphDB.php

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

