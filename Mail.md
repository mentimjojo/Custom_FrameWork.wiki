For easy mail sending the framework contains a build in mailer function. You can use this to easily create a mail and send it. It also contains a template system so you can set templates for specific mails. All templates and messages are in HTML. This class supports method chaining.

__Class content:__
* [Basic mail settings](https://github.com/mentimjojo/Custom_FrameWork/wiki/Mail#basic-mail-settings)
* [Receivers mail](https://github.com/mentimjojo/Custom_FrameWork/wiki/Mail#receivers)
* [Content mail](https://github.com/mentimjojo/Custom_FrameWork/wiki/Mail#content-mail)
* [Finish mail](https://github.com/mentimjojo/Custom_FrameWork/wiki/Mail#finish-mail)

## Basic mail settings
This are the basic mail settings, such as template, sender, etc. 

#### Create mail object
First we need to create an instance of the mailer object.

```php
$mail = new Mailer();
```

#### Mail template (Optional)
Set the mail template of the mail, you can create new templates in _'resources/Templates/'_. You can also find the default mail template in that folder and edit it. This method automatically points to the templates folder. So create new templates there.

```php
$mail->setTemplate('template_name.html');
```

#### Sender
Set the sender of the mail with the name of the sender. For example _'no-reply@domain.com'_. 

```php
$mail->setSender('name', 'email');
```

## Receivers
The methods to set the receivers of the mail. There are 3 types of receivers, the normal receiver, a CC receiver, and a BCC receiver. The BCC receiver is a invisible one. So other receivers won't see it.

#### Normal receiver
Set the normal receiver and the name.

```php
$mail->setReceiver('name', 'email');
```

#### CC receiver
Set CC receiver and the name.

```php
$mail->setCC('name', 'email');
```

#### BCC receiver
Set the BCC receiver and the name.

```php
$mail->setBCC('name', 'email');
````

## Content mail
The content of the mail are the subject and the message of it. 

#### Subject
Set the subject of the mail.

```php
$mail->setSubject('subject');
```

#### Message
Set the message of the mail. This can contains HTML.

```php
$mail->setMessage('message');
```

## Finish mail
The only thing left to do is actually send the mail.

#### Send
Send the mail

```php
$mail->send();
``` 