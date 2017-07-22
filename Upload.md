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
Set the minimal file size that the uploaded file should have. The default minimal size is 0MB. The size is in MB's.

```php
$upload->setMinSize(size);
```

### Set maximal file size
Set the maximal file size that the uploaded file can have. The default is 50MB. The size is in MB's.

```php
$upload->setMaxSize(size);
```

### Set minimal amount of files
Set the minimal amount of files that should be uploaded.

```php
$upload->setMinFiles(amount);
```

### Set maximal amount of files
Set the maximal amount of files that can be uploaded.

```php
$upload->setMinFiles(amount);
```