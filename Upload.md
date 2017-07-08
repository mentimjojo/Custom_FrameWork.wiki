Upload files to _'resources/Storage/Files'_, you can upload 1 or multiple files. Based on the settings you give the class. This class supports method Chaining.

### Create upload instance
First you need to create an instance of the upload class.

```php
$upload = new Upload();
```

### Upload path
Set the upload path. The path is default set to files storage. But if you want to create an folder inside the files storage you can save your files there. This method will automatically create the folder if it not exists. 

```php
$upload->setUploadPath('path/to/upload');
```

### Set minimal file size
Set the minimal file size that the uploaded file should have. The default minimal size is 0MB. Enter the file size in MB as the parameter.

```php
$upload->setMinSize(size);
```