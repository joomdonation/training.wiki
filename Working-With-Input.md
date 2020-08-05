# Lấy về input object

Cách đơn giản nhất đề lấy về input object là thông qua application

```php
$input = JFactory::getApplication()->input;
```
Tuy nhiên, khi làm việc với components from our team, trong controller và trong view classes, chúng ta cần lấy input thông qua input property của những class này. Lí do là vì our components support HMVC

```php
// Trong controller code
$input = $this->input;
// Trong view code
$input = $this->input;
```

# Lấy về dữ liệu

Khi làm việc với dữ liệu, bạn cần lưu ý rằng dữ liệu là do người dùng nhập vào (và họ có thể thay đổi, kể cả dữ liệu truyền trên URL). Quy tắc là không nên tin tưởng vào dữ liệu do người dùng nhập, bạn có thể nghĩ rằng dữ liệu từ biến id là một số nguyên nhưng thực tế người dùng có thể truyền vào đó một chuỗi (string), thậm chí là 1 câu SQL gây ra lỗi SQL injection. Vì vậy, khi lấy về dữ liệu, ta phải dùng hàm tương ứng để tránh có lỗ hổng (không để hacker có cơ hội hack vào code của ta)

- Nếu dữ liệu của bạn là một số nguyên (ví dụ id của bản ghi..), ta cần dùng hàm ->getInt
```php
$id     = $input->getInt('id'); // Hoặc $id = $input->get('id', 0, 'int');
$Itemid = $input->getInt('Itemid'); // Trả về ID của active menu item
```
- Nếu bạn cần lấy về option (tên component), task (giá trị biến task, quyết định hàm nào trong controller nào sẽ được thực hiện), view (tên view), layout (tên layout), sử dụng hàm ->getCmd();

```php
$option = $input->getCmd('option');
$view   = $input->getCmd('view');
$layout = $input->getCmd('layout');
$task   = $input->getCmd('task');
```

- Nếu bạn cần lấy về dữ liệu là một chuỗi, sử dụng hàm getString

```php
$firstName = $input->getString('first_name');
$lastName  = $input->getString('last_name');
```

- Nếu dữ liệu cần lấy về là một mảng, sử dụng hàm get với array filter

```php
$cid = $input->get('cid', [], 'array');
```

Nếu từng phần tử của mảng là một số nguyên, ta có thể sử dụng \Joomla\Utilities\ArrayHelper::toInteger để convert và chắc chắn mọi phần tử của mảng là một số nguyên

```php
$cid = \Joomla\Utilities\ArrayHelper::toInteger($cid);
```

- Nếu dữ liệu là một số thập phân, ta có thể sử dụng hàm ->getFloat

```php
$price = $input->getFloat('price'); // Hoặc $price = $input->get('price', 0, 'float');
```

- Nếu dữ liệu là HTML, sử dụng hàm getHtml
```php
$description = $input->getHtml('description');
```

# Sử dụng hàm get

Khi bạn gọi các hàm trên, thực chất là Joomla sẽ gọi hàm ->get của input class và sử dụng filter tương ứng. Hàm ->get có ba tham số:
```php
/**
 * Gets a value from the input data.
 *
 * @param   string  $name     Name of the value to get.
 * @param   mixed   $default  Default value to return if variable does not exist.
 * @param   string  $filter   Filter to apply to the value.
 *
 * @return  mixed  The filtered input value.
 *
 * @since   11.1
 */
public function get($name, $default = null, $filter = 'cmd')
```
- Tham số đầu tiên là tên của biến bạn cần lấy dữ liệu
- Tham số thứ 2 là giá trị mặc định (khi biến bạn cần lấy dữ liệu không được truyền đi trong request (GET hoặc POST)
- Tham số thứ 3 là filter được áp dụng cho dữ liệu trả về để có được dữ liệu với kiểu mong muốn. Joomla hỗ trợ những loại filter sau:

```php

 *                           INT:       An integer, or an array of integers,
 *                           UINT:      An unsigned integer, or an array of unsigned integers,
 *                           FLOAT:     A floating point number, or an array of floating point numbers,
 *                           BOOLEAN:   A boolean value,
 *                           WORD:      A string containing A-Z or underscores only (not case sensitive),
 *                           ALNUM:     A string containing A-Z or 0-9 only (not case sensitive),
 *                           CMD:       A string containing A-Z, 0-9, underscores, periods or hyphens (not case sensitive),
 *                           BASE64:    A string containing A-Z, 0-9, forward slashes, plus or equals (not case sensitive),
 *                           STRING:    A fully decoded and sanitised string (default),
 *                           HTML:      A sanitised string,
 *                           ARRAY:     An array,
 *                           PATH:      A sanitised file path, or an array of sanitised file paths,
 *                           TRIM:      A string trimmed from normal, non-breaking and multibyte spaces
 *                           USERNAME:  Do not use (use an application specific filter),
 *                           RAW:       The raw string is returned with no filtering,
 *                           unknown:   An unknown filter will act like STRING. If the input is an array it will return an
 *                                      array of fully decoded and sanitised strings.
```

Ví dụ:

```php
$id          = $input->get('id', 0, 'int');
$option      = $input->get('option', '', 'cmd');
$firstName   = $input->get('first_name', '', 'string');
$description = $input->get('first_name', '', 'html');
$price       = $input->get('price', 0, 'float');
```

# Lấy dữ liệu từ GET và POST

Khi bạn lấy dữ liệu trực tiếp từ $input, nó sẽ bao gồm dữ liệu của cả GET và POST. Nếu bạn chỉ lấy dữ liệu từ GET, sử dụng $input->get. Tương tự nếu lấy dữ liệu từ POST, sử dụng $input->post

Ví dụ:

```php
$id          = $input->get->getInt('id', 0);
$description = $input->post->getHtml('description');
```

# Lấy về toàn bộ dữ liệu trong input

Tiếc là Joomla input không có cách đơn giản nào để lấy toàn bộ dữ liệu từ input. Nhưng trong our extensions, ta có thể dùng hàm getData()

```php
$data = $this->input->getData();
```

Khi sử dụng hàm này, hệ thống sẽ tự động filter data cho từng biến input để an toàn. Nếu vì lí do nào đó mình không muốn filter (ví dụ khi data được nhập trong backend), ta có thể truyền một tham số:

```php
$data = $input->getData(RAD_INPUT_ALLOWRAW);
```