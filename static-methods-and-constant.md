# Constants

- JPATH_ROOT: Trả về đường dẫn đến root folder của website. 
```php
echo JPATH_ROOT; // Hiển thị D:\www\joomla
```
- JPATH_ADMINISTRATOR: Trả về đường dẫn đến administrator folder của website. 
```php
echo JPATH_ADMINISTRATOR; // Hiển thị D:\www\joomla\administrator
```
- JPATH_COMPONENT: Trả về đường dẫn đến component đang được chạy hiện tại. Giả sử chúng ta đang làm việc với com_training. 
```php
echo JPATH_COMPONENT; // Ở ngoài frontend sẽ trả về D:\www\joomla\components\com_training, ở backend sẽ trả về D:\www\joomla\administrator\components\com_training . Nói chung nên hạn chế dùng constant này
```

# Global Static Methods

- JUri::root(true): Chứa url (không bao gồm scheme và domain) của site. 

```php
echo JUri::root(true); // Trả về /joomla
```
- JUri::root(): Chứa URL của site (bao gồm schema, domain và subfolder nếu có) - đã bao gồm / character ở end

```php
echo JUri::root(); // Trả về http://localhost/joomla/
```

Thông thường JUri::root(true) dùng để tạo link tới resources như css, js files hoặc images


