The build-in routes system. With this you can easily create an paging system to load different pages. This class is completely static. 

### Set default page
Set the default page which is load when there is no other page parameter is given in the URL, or when the page parameter doesn't exist. You can set the path to the file. The path automatically starts in the public folder. 

```php
Routes::setDefault('path/to/file');
```

### Create new route
Create an new route to a page (file). When created you can visit the page with _'domain.com/route-name'_

```php
Routes::create('name', 'path/to/file');
```

### Load routes
Load the routes on a specific place. So you can build a system around the pages.

```php
Routes::load();
```