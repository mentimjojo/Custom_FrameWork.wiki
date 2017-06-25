For easy mail sending the framework contains a build in mailer function. You can use this to easily create a mail and send it. It also contains a template system so you can set templates for specific mails. All templates and messages are in HTML. This class supports method chaining.

### Create mail object
First we need to create an instance of the mailer object.

```php
$mail = new Mailer();
```

### Mail template (Optional)
Set the mail template of the mail, you can create new templates in _'resources/Templates/'_. You can also find the default mail template in that folder and edit it. This method automatically points to the templates folder. So create new templates there.

```php
$mail->setTemplate('template_name.html');
```

### Sender
Set the sender of the mail with the name of the sender. For example _'noreply@domain.com'_. 

```php
$mail->setSender('name', 'email');
```
