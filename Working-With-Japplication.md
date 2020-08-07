# Lấy về application object
```php
$app = JFactory::getApplication();
```

# Lấy dữ liệu từ input
- Từ application object above, ta có thể truy cập vào dữ liệu từ request (thông thường là lấy về dữ liệu từ GET) thông qua thuộc tính input của application. Chẳng hạn, khi người dùng truy cập vào url **index.php?option=com_training&view=item&layout=default&id=100** ta có thể lấy về dữ liệu như sau:

```php
$input  = $app->input;
$option = $input->getCmd('option'); // Trả về com_training
$view   = $input->getCmd('view'); // Trả về item
$layout = $input->getCmd('layout'); // Trả về layout
$task   = $input->getCmd('task'); // Trả về ''
$id     = $input->getInt('id'); // Trả về 100
```

- Lưu ý rằng ta có thể lấy trực tiếp mà không phải thông qua biến input

```php
$option = $app->input->getCmd('option');
$view   = $app->input->getCmd('view');
$layout = $app->input->getCmd('layout');
$task   = $app->input->getCmd('task');
$id     = $app->input->getInt('id');
```
# Redirect
Ta cũng có thể sử dụng redirect method from application object để redirect users đến bất cứ URL nào mình muốn (kể cả external URL)

```php
$app->redirect('index.php?option=com_training&view=items');
$app->redirect('https://joomdonation.com');
```

# Add system message
Sử dụng $app để add a system messages to queue

```php
$app->enqueueMessage('This is a message');
$app->enqueueMessage('This is a warning', 'warning');
$app->enqueueMessage('This is an error message', 'error');
```

## Lấy về active menu item
Sử dụng app để lấy về active menu item của trang hiện tại (thỉnh thoảng được sử dụng ở frontend)

```php
$active = $app->getMenu()->getActive();
```
# Kiểm tra frontend và backend

Thỉnh thoảng, mình sẽ có nhu cầu xem code hiện tại chạy trong frontend hoặc backend. Khi đó mình có thể sử dụng hàm **isClient**

```php
if ($app->isClient('site'))
{
// Code được chạy ở frontend
}

if ($app->isClient('administrator'))
{
// Code được chạy ở backend
}
```
