The build in database feature. You can use it to connect to you're database. Currently we support 4 different database engines. You will find everything underneath. This class supports method chaining.

## Engines supported
* MySQL/PDO (pdo)
* MySQL/MySQLi (mysqli)
* MSSQL (mssql)
* SQLite3 (sqlite3)

## Methods

### Create the database object
First we have to create an instance of our database object.

```php
$database = new Database();
```

### Set the name of the database connection
Set the name of the database connection. The name is used later for SQL Query's. Also this way you can support multiple database connections. 

```php
$database->setName('name');
```

### Set the database connection engine
Set the engine type of the database connection. See the list above for supported engines. Fill in the clean name, which is the name between the brackets.

```php
$database->setEngine('engine');
```

### Set Microsoft server (optional)
Set the Microsoft server, this is only required when using MSSQL database. 

```php
$database->setMsServer('server-name', port);
```

### Set file name (Optional)
Set the file name, this is only required when using SQLite3 database.

```php
$database->setFileName('name');
```

### Set credentials
Set credentials for the connection with your Database.

```php
$database->setCredentials(host, db_name, user, password);
```

### Create connection
Create the connection. After this the connection is created and you will get an message back if the connection is successful.

```php
$database->createConnection();
```

### Set global (Optional)
Set the database connection as global. If you use this the query system will automatically use this connection as default.

```php
$database->setGlobal();
```

