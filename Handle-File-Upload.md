# Điều kiện
Để hỗ trợ file upload, ta cần có 2 điều kiện:

1. Trong thể form, bạn cần có **enctype="multipart/form-data"**

2. Trong form, bạn có thể input type="file"

```html
<input type="file" name="attachment" />
```

# Xử lý upload
```php
$input = JFactory::getApplication()->input;

$attachment = $input->files->get('attachment');

// Đường dẫn lưu trữ file upload
$pathUpload = JPATH_ROOT.'/administrator/com_training/attachments';

// Biến lưu các file types được phép upload, trong trường hợp này, ta cho phép upload các file types: txt, csv, zip, doc, docx, pdf
$allowedExtensions = ['txt', 'csv', 'zip', 'doc', 'docx', 'pdf'];

// Tên của file do người dùng chọn
$fileName          = $attachment['name'];

// Sử dụng hàm JFile::getExt để lấy về file extension của file mà người dùng upload
$fileExt           = JFile::getExt($fileName);

// Nếu file extension allowed, process upload
if (in_array(strtolower($fileExt), $allowedExtensions))
{
     // Gọi hàm JFile::makeSafe để sanitize filename, để nó không chứa các ký tự đặc biệt
     $fileName = JFile::makeSafe($fileName);

     
     // Gọi hàm JFile::upload để xử lý upload
     JFile::upload($attachment['tmp_name'], $pathUpload . '/' . $fileName);
}

```

Sau đoạn lệnh ở trên, hệ thống sẽ upload file mà người dùng chọn vào thư mục administrator/com_training/attachments trên site của bạn. Tên của file đã được upload thông thường sẽ được lưu vào database để thực hiện các thao tác xử lý trong tương lai.