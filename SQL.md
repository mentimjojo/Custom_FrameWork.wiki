The SQL class let's you create easily query's with you're database connections. This class is completely static, so you don't have to create an instance of this object. This class supports method chaining.

### Set connection (Optional)
Set the connection to use. If you have a global connection set this method is not required. Otherwise it's required.

```php
SQL::useConnection('name');
```

### Set query
Set the query to run. If you're using PDO for example, you can use ':parameter' in your query's. Those parameters will be replaced by the parameters method. More information about that underneath. 

```php
SQL::setQuery('SELECT * FROM table');
```


### Set parameters (Optional)
Set the parameters for the query. This is only required when using PDO and parameters in you're query.

```php
SQL::setParamameters(array('param1', 'param2', 'param3', 'etc'));
```

### Execute the query
Execute and run's the query. Return's array if query was successful. If you want the return you need to use the method underneath.

```php
SQL::execute();
```

### Get return of the query
Get the return of the query. Return's the complete return of the query.

```php
SQL::getReturn();
```


