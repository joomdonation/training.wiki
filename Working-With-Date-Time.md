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