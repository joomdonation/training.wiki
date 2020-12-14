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
