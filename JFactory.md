Sử dụng JFactory cho phép lấy về các global objects

# Get về current user object
```php
$user = JFactory::getUser();
```

# Get về database object
$db = JFactory::getDbo();

# Get global configuration data
$config = JFactory::getConfig();

echo $config->get('offset'); // Trả về timezone sử dụng trên website

echo $config->get('mailfrom'); // Trả về from email sử dụng để send email trong Joomla

echo $config->get('fromname'); // Trả về from name sử dụng để send email trong Joomla

echo $config->get('editor'); // Trả về editor mặc định được sử dụng trên website (Tiny MCE, JCE....)

# Get document object
$document = JFactory::getDocument();

Sau lệnh này, bạn có thể sử dụng các methods cho JDocument class như addScript (để add javascript file), addStyleSheet (để add css file), addScriptDeclaration (để add javascript code), addStyleDeclaration (để add inline css)

# Get JDate object

- Lấy về ngày tháng hiện tại
```php
$date = JFactory::getDate();

echo $date->format('Y-m-d H:i:s'); // Hiển thị date dưới định dạng mình muốn. Các tham số có thể đưa vào https://www.php.net/manual/en/datetime.format.php

echo $date->toSql(); // Trả về date với format có thể lưu vào database Y-m-d H:i:s format

- Bạn có thể truyền vào một ngày tháng bất kỳ hoặc một chuỗi có thể hiểu được bởi php

$date = JFactory::getDate('2020-12-31');
$date = JFactory::getDate('today');
$date = JFactory::getDate('tomorrow');
$date = JFactory::getDate('yesterday');
$date = JFactory::getDate('next week');
$date = JFactory::getDate('next moth');
$date = JFactory::getDate('next year');

Tham khảo thêm https://www.php.net/manual/en/datetime.formats.relative.php nếu cần thiết