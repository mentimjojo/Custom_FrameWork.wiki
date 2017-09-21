You can use the setting class to set the framework preferences. These settings are created to help you set some basic information. You will find each setting option in here, what they do, and how use them, with an code example.

### Debug
You can enable/disable the debug feature. If you enable it you can see every error that occur. If you disable it, all the errors will be logged in _'resources/Logs/Errors'_.

```php
Settings::toggleDebug(bool)
```

### SSL
You can enable/disable SSL. If you enable it the website will automatically switch to SSL, even when you try to visit the website on non SSL. When you disable it, the website will force non SSL.

```php
Settings::toggleSSL(bool)
```

### Timezone
You can set the timezone of the server. The default timezone is _'Europe/Amsterdam'_. You can find all the supported timezone's [here](http://php.net/manual/en/timezones.php).

```php
Settings::setTimezone('Europe/Amsterdam')
```

### Set
Set your own settings.

```php
Settings::set("key", value);
```

### Get
Get your own custom settings.

```php
Settings::get("key");
```