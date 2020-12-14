# Lấy về user hiện tại (current user who is accessing to the site)
```php
$user = JFactory::getUser();

// Kiểu tra xem user logged in or not
if ($user->id)
{
	echo 'User Logged In';
}
else
{
	echo 'The user is not logged in';
}

// Lấy về các thông tin cơ bản của user
echo $user->id;// Trả về ID của user
echo $user->name; // Trả về name của user
echo $user->username; // Trả về username của user
echo $user->email; // Trả về email của user
$user->get('groups'); // Trả về mảng ID các user groups mà người dùng được assign vào. Có thể dùng print_r($user->get('groups')) để kiểm tra;
$user->getAuthorisedViewLevels(); // Trả về mảng bao gồm ID các access level của user. Thông thường hay được dùng trong các câu truy vấn để show ra các items mà người dùng có quyền truy cập query->where('tbl.access IN (' . implode(',', $user->getAuthorisedViewLevels()) . ')');

```

# Lấy về user bất kỳ với certain ID

```php
$user = JFactory::getUser(304); // 304 is ID of admin account

Sau khi load user object với ID đó, mình có thể dùng các hàm tương tự phía trên

# Truy vấn user data
Trong Joomla, dữ liệu cho users được lưu trong bảng #__users. Mình có thể query bảng #__users để lấy về dữ liệu cần thiết. Ví dụ:

```php
$usermame = 'admin';
$db       = JFactory::getDbo();
$query    = $db->getQuery(true)
	->select('*')
	->from('#__users')
	->where('username = ' . $db->quote($usermame));
$db->setQuery($query);
$user = $db->loadObject();

if ($user->id)
{
	// Username is correct
}
else
{
	echo 'No user with the given User ID';
}
```
