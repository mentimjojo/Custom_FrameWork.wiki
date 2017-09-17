The download class allows you the download any file inside 'resources/Storage/Files' folder. This class supports method chaining.
 
### Create download object
First you need to create an object (instance) of the download class.

```php
$download = new Download();
```

### Set download name
Set the name of the downloaded file. This name is used on the client side as the targeted file name.

```php
// Without extension. So only set name, not name.txt
$download->setName("name");
```

### Set the file to download
Set the file to download, the path is automatically inside 'resources/Storage/Files'.

```php
// File only
$download->setFile("file.txt");

// If subfolder inside 'resources/Storage/Files'
$download->setFile("subfolder/file.txt");
```

### Download the file
Download the file to the client.

```php
$download->get();
```