Thông thường nếu trên form bạn cho phép người dùng upload image (chẳng hạn image cho events, image cho products...),  bạn sẽ muốn resize uploaded image về một size được cấu hình trong hệ thống của bạn. Để thực hiện resize, bạn sử dụng class JImage

```php
$source      = JPATH_ROOT . '/images/com_training/products/product1.jpg';
$destination = JPATH_ROOT . '/images/com_training/products/thumb_product1.jpg';
$width       = 200;
$height      = 300;

$fileExt = strtoupper(JFile::getExt($source));

if ($fileExt == 'PNG')
{
	$imageType = IMAGETYPE_PNG;
}
elseif ($fileExt == 'GIF')
{
	$imageType = IMAGETYPE_GIF;
}
elseif (in_array($fileExt, ['JPG', 'JPEG']))
{
	$imageType = IMAGETYPE_JPEG;
}
else
{
	$imageType = '';
}

$image = new JImage($source);
```

Có 2 lựa chọn để resize image:

1. Resize giữ nguyên tỉ lệ width, height của image ban đầu, khi đó bạn dùng hàm **resize**

```php
$image->cropResize($width, $height, false)
     ->toFile($destination, $imageType);
```

Hai câu lện trên sẽ thực hiện resize ảnh ban đầu rồi lưu vào đường dẫn $destination

2. Resize sử dụng đúng width và height bạn mong muốn, khi đó bạn sử dụng cropResize
```php
$image->cropResize($width, $height, false)
	->toFile($destination, $imageType);
```