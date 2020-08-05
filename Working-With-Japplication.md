- Lấy về application object
```php
$app = JFactory::getApplication();
```
- Từ application object above, ta có thể truy cập vào dữ liệu từ request (thông thường là lấy về dữ liệu từ GET) thông qua thuộc tính input của application

```php
$input  = $app->input;
$option = $input->getCmd('option');
$view   = $input->getCmd('view');
$layout = $input->getCmd('layout');
$task   = $input->getCmd('task');
$id     = $input->getInt('id');
```

- Lưu ý rằng ta có thể lấy trực tiếp mà không phải thông qua biến input

```php
$option = $app->input->getCmd('option');
$view   = $app->input->getCmd('view');
$layout = $app->input->getCmd('layout');
$task   = $app->input->getCmd('task');
$id     = $app->input->getInt('id');
```

Ta cũng có thể sử dụng redirect method from application object để redirect users đến bất cứ URL nào mình muốn (kể cả external URL)

```php
$app->redirect('index.php?option=com_training&view=items');
$app->redirect('https://joomdonation.com');
```

Sử dụng $app để add a system messages to queue

```php
$app->enqueueMessage('This is a message');
$app->enqueueMessage('This is a warning', 'warning');
$app->enqueueMessage('This is an error message', 'error');
```

Sử dụng app để lấy về active menu item hiện tại (thỉnh thoảng được sử dụng ở frontend)

```php
$active = $app->getMenu()->getActive();
```



