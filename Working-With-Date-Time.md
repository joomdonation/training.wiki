# Hiển thị ngày tháng theo định dạng mong muốn

- Thông thường trong Joomla, dữ liệu datetime được lưu ở UTC timezone

```php
$row->created_date = JFactory::getDate()->toSql();
```

- Sau đó khi hiển thị, ta có thể dùng JHtml Date. Khi đó, datetime sẽ được hiển thị, phụ thuộc vào timezone của user đang login hiện tại (hoặc website timezone nếu người dùng chưa login)

```php
echo JHtml::_('date', $row->created_date , 'm-d-Y H:i:s');
```

- Nếu muốn hiển thị chính xác datetime như những gì được lưu trong database (không phụ thuộc user timezone), ta có thể truyền tham số thứ 4 = null

```php
echo JHtml::_('date', $row->created_date , 'm-d-Y H:i:s', null);
```

Để xem các tham số có thể được sử dụng cho date format, check https://www.php.net/manual/en/datetime.format.php

# Làm việc với Datetime thông qua JDate

Joomla có JDate class (extends PHP DateTime) class https://www.php.net/manual/en/class.datetime.php giúp cho việc làm với datetime trở lên tiện lợi hơn

## Tạo date object

+ Với ngày giờ cụ thể

```php
$date = JFactory::getDate('2020-12-31 20:00:00');
```
+ Với ngày giờ hiện tại
$date = JFactory::getDate();

+ Với Relative Formats https://www.php.net/manual/en/datetime.formats.relative.php
```php
$date = JFactory::getDate('now');
$date = JFactory::getDate('tomorrow');
$date = JFactory::getDate('yesterday');
$date = JFactory::getDate('next week');
$date = JFactory::getDate('next month');
$date = JFactory::getDate('next year');
$date = JFactory::getDate('previous year');
```

## add

Method này cho phép cộng thêm 1 khoảng thời gian nhất định (năm, tháng, ngày, giờ, phút, giây....) vào một ngày tháng có sẵn

```php
$date->add(new DateInterval('P4D')); // Cộng thêm 4 ngày
$date->add(new DateInterval('P1Y3M4D')); // Cộng thêm 1 năm, 3 tháng, 4 ngày
$date->add(new DateInterval('P3H4M2S')); // Cộng thêm 3 giờ, 4 phút, 2 giây
$date->add(new DateInterval('P1DT3H4M2S')); // Cộng 1 ngày thêm 3 giờ, 4 phút, 2 giây. Lưu ý nếu có cả date và time thì phải phân cách bằng T
```

Tra cứu https://www.php.net/manual/en/dateinterval.construct.php để hiểu các string có thể được sử dụng trong chuỗi truyền vào DateInterval

## sub
Method này cho phép cộng thêm 1 khoảng thời gian nhất định (năm, tháng, ngày, giờ, phút, giây....) vào một ngày tháng có sẵn

```php
$date->sub(new DateInterval('P4D')); // Trừ đi 4 ngày
$date->sub(new DateInterval('P1Y3M4D')); // Trừ đi 1 năm, 3 tháng, 4 ngày
$date->sub(new DateInterval('P3H4M2S')); // Trừ đi 3 giờ, 4 phút, 2 giây
$date->sub(new DateInterval('P1DT3H4M2S')); // Trừ đi 1 ngày thêm 3 giờ, 4 phút, 2 giây. Lưu ý nếu có cả date và time thì phải phân cách bằng T
```
## modify

Method này cho phép chỉnh sửa (add/sub) một khoảng thời gian nào đó vào 1 $date object

$date->modify('+1 day'); // Thêm 1 ngày vào date time hiện tại
$date->modify('+2 day'); // Them 2 ngày vào date time hiện tại
$date->modify('-2 minutes');
$date->modify('+2 month');

## So sánh 2 dates

$date1 = JFactory::getDate('2020-12-31 10:00:00');
$date2 = JFactory::getDate('2020-11-31 10:00:00');

var_dump($date1 > $date2); // true
var_dump($date1 < $date2); // false
var_dump($date1 == $date2); // false

## Tính toán sự khác ngay giữa 2 datetime sử dụng datediff

Method này cho phép tính toán sự khác nhau giữa 2 ngày giờ. Kết quả trả về là 1 dateinterval object https://www.php.net/manual/en/dateinterval.construct.php

```php
$date1 = JFactory::getDate('2020-12-31 10:00:00');
$date2 = JFactory::getDate('2020-11-31 10:00:00');
$diff = $date1->diff($date2);
var_dump($diff);
echo echo $diff->days; // Hiển thị số ngày khác nhau tính theo đơn vị ngày
```

Từ đó, ta có thể tính ra xem 2 dates hơn kém nhau bao nhiêu năm, tháng, ngày, giờ, phút, giây. Chú ý rằng để trả về tổng số ngày khác nhau, ta có thể sử dụng echo $diff->days;

## Làm việc với timezone

Đây có lẽ là phần khó nhất khi làm việc với datetime. Tất cả các đoạn code ở trên đều mặc định làm việc với GMT/UTC timezone. Giả sử chúng ta muốn làm việc tới timezone của website:

- Tạo ra date object với timezone của website
```php
$date = JFactory::getDate('now', JFactory::getConfig()->get('offset')); 
$date = JFactory::getDate('2020-12-31 19:45:00', JFactory::getConfig()->get('offset')); 
```

- Trả về ngày giờ của date theo website timezone

```php
echo $date->format('Y-m-d H:i:s', true);
```

- Trả về ngày giờ hiện tại theo UTC/GMT timezone

```php
echo $date->format('Y-m-d H:i:s');
```

Như vậy, có thể thấy nếu muốn lấy ngày giờ hiện tại theo timezone của website, ta có thể dùng
$date = JFactory::getDate('now', JFactory::getConfig()->get('offset')); 
echo $date->format('Y-m-d H:i:s', true);

Chú ý rằng khi gọi hàm format, nếu tham số thứ 2 bằng true thì hệ thống sẽ trả về date time theo timezone mình truyền vào khi tạo date object. Nếu false thì sẽ trả về datetime theo UTC/GMT timezone
