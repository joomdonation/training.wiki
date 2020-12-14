Sử dụng JFactory cho phép lấy về các global objects

# Get về current user object
```php
$user = JFactory::getUser();
```

# Get global configuration data
$config = JFactory::getConfig();

echo $config->get('offset'); // Trả về timezone sử dụng trên website

echo $config->get('mailfrom'); // Trả về from email sử dụng để send email trong Joomla

echo $config->get('fromname'); // Trả về from name sử dụng để send email trong Joomla

