Trong Joomla, để send emails, ta sử dụng mailer object.

```php
$mailer = JFactory::getMailer();
```

# Basic mailer setup
Mặc định, Joomla sẽ sử dụng From Name and From Email để send email. Nếu ta muốn sử dụng From Name and From Email khác (ví dụ, cấu hình riêng từ component của mình), tat có thể sử dụng hàm **setSender**

```php
$fromName = 'Ossolution Team';
$fromEmail = 'services@joomdonation.com';
$mailer->setSender([$fromEmail, $fromName]);
```

Mặc định, Joomla sẽ send plain text email. Nếu bạn muốn send HTML email, sử dụng **isHtml** method. $mailer->isHtml(true); sẽ send HTML email và $mailer->isHtml(false); sẽ send plain text email

```php
$mailer->isHtml(true);
```

# Basic Usage
Để send email, tất nhiên bạn cần có subject, nội dung của email cần send và email bạn muốn gửi email đến. Sử dụng các method setSubject, setBody, addRecipient để thiết lập các thông tin này

```php
$subject = "Test Email Subject";
$body    = "This is a test email subject. You can also use HTML here";

$mailer->setSubject($subject)
	->setBody($emailBody);
$mailer->addRecipient('tuanpn@joomdonation.com');
```

Sau khi thiết lập đầy đủ thông tin, gọi hàm Send() để thực hiện send email
```php
$mailer->Send();
```

# Advanced Usage
Thông thường khi email được send và người dùng nhận được email, khi họ click vào Reply button to reply to email, the email mà bạn set ở biến $fromEmail phía trên sẽ nhận được email reply. Nếu bạn muốn sử dụng 1 email khác, bạn có thể dùng **addReplyTo** method:

```php
$mailer->addReplyTo('admin@joomdonation.com');
```



Nếu muốn gửi file đính kèm (attachment) trong email, ta có thể sử dung addAttachment method

```php
$attachmentFile = JPATH_ROOT.'/mycv.pdf';
$mailer->addAttachment($attachmentFile); 
```

Với sample code ở phía trên, hệ thống sẽ send file mycv.pdf đến user (file này ở root folder của website)

Nếu bạn muốn send BCC email đến một vài người khác, sử dụng addBcc method

```php
$mailer->addBcc('email1@joomdonation.com');
```

Trong trường hợp muốn BCC đến nhiều emails, khi gọi hàm addBCC, bạn có thể truyền vào một mảng các email

```php
$mailer->addBcc(['email1@joomdonation.com', 'email2@joomdonation.com']);
```
Cuối cùng, sử dụng addRecipient method để thiết lập email sẽ nhận được email bạn send và sử dụng Send method để send

```php

$mailer->Send();
```
