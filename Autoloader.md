The AutoLoader is a system which is used to load the complete internal system. It can also be used to load your files. It's mainly purpose is to load php files, for example your site controllers. Beneath you will find how to use this system.

### Load files
Load all the php files in a specific folder, and also the folders inside that specific folder, en the files in those folders, and so on. The second parameter to filter some folders inside the path, or filter some files is optional.

```php
AutoLoader::load('path/to/load', array('filter/some/folder/for/not/loading/optional'));
```
