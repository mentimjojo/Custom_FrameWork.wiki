For easy mail sending the framework contains a build in mailer function. You can use this to easily create a mail and send it. It also contains a template system so you can set templates for specific mails. All templates and messages are in HTML. This class supports method chaining.

### Create mail object
First we need to create an instance of the mailer object.

```php
$mail = new Mailer();
```