The updater is an easy way to keep the framework up to date, and receive the newest features and bug fixes. The updater aso contains a releases system so you can access previous releases, but aso access upcoming releases. Beneath you will find all methods the updater contains.

### Set access token (Optional)
If your ip get blocked by the Github api for connection to many times you can add a github access token so you have access again to updates. 

```php
FW_Updater::setAccessToken("token");
```

### Get current release
Get the current release which you're are using. Returns an array with version, release name and description.

```php
FW_Updater::getCurrent();
```

### Get latest release
Get the latest release. Returns an array with version, release name and description.

```php
FW_Updater::getLatest();
```

### Get one release
Get one specific release. You can enter the version number as parameter. Returns an array with version, release name and description.

```php
FW_Updater::getOneRelease('0.0.001');
```

### Get upcoming release
Get upcoming release, with the latest features, bug fixes and changes. Returns an array with version, release name and description.

```php
FW_Updater::getUpcomingRelease();
```

### Get all releases
Get all public releases. Returns an multidimensional array with versions, release names, and descriptions. 

```php
FW_Updater::getAllReleases();
```

### Find update
Find an update for you're framework. If there is a update available it will return een Boolean on true, en new version number + change log.

```php
FW_Updater::findUpdate();
```

### Install update
Install the available update. If success it will return an Boolean on true, if an error happend you will get an Boolean false, and the error message.

```php
FW_Updater::installUpdate();
```