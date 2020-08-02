Class RADModelAdmin được sử dụng khi bạn cần có 1 model class cho phép handle:

- Add/Edit Item
- Publish, Unpublish, Delete selected Items

1. Save Item Process

Quá trình lưu dữ liệu vào database được thực hiện trong hàm store của model class. Chúng ta sẽ review những công đoạn chính trong hàm này:

```php
public function store($input, $ignore = array())
{	
	$row   = $this->getTable();
	
        $isNew = true;
	
        $id    = $input->getInt('id');
	
        if ($id)
	{
		$isNew = false;
		$row->load($id);
	}

	// Pre-process the input data
	$this->beforeStore($row, $input, $isNew);

	$data = $input->getData();
	$row->bind($data, $ignore);	
        $row->store();
	
        
	$input->set('id', $row->id);

	// Post process after the record stored into database
	$this->afterStore($row, $input, $isNew);
}
```
- Câu lệnh đầu tiên lấy về một table object. Về cơ bản, mỗi một item mà bạn add/edit đều có một bảng riêng để lưu dữ liệu. Với mỗi bảng như vậy (cần có chức năng thêm, sửa, xóa....), mình cần định nghĩa 1 table class. Mỗi table class gắn với 1 bảng trong cơ sở dữ liệu. Tất cả các table class này đều được lưu trong thư mục table của component.

- Các câu lệnh tiếp theo load dữ liệu của bản ghi hiện tại đang được edit (trong trường hợp edit một existing record). Chúng ta có một biến $isNew để biết được ta đang thêm 1 bản ghi mới hoặc edit một existing record. Khi thêm mới, $isNew = true, khi edit, $isNew = false.

- Tiếp theo, hệ thống gọi hàm beforeStore của model. Much đích của việc gọi hàm này là cho phép từng model cụ thể (ví dụ item model, category model...) thực hiện các thao tác tiền sử lý dữ liệu người dùng nhập trên form trước khi dữ liệu này được lưu vào database. Ví dụ bạn có 1 trường cho phép chọn nhiều items (checkboxes trên form) nhưng dữ liệu cho trường đó lại được lưu trong database phân cách nhau = dấu , thì mình có thể sử lý dữ liệu đó. Hoặc nếu item bạn đang add/edit có upload file, bạn có thể sử lý file upload trong hàm beforeStore này:

```php
// Lấy dữ liệu từ checkboxes (do người dùng chọn)
$checkboxes = $input->get('checkboxes', [], 'array');
// Sử dụng hàm implode để có dữ liệu của các checkbox được chọn cách nhau = dấu ,
$checkboxes = implode(',', $checkboxes);
// Store lại input. Lúc này, dữ liệu của field checkboxes đã ở dạng string, và có thể lưu vào database)
$input->set('checkboxes', $checkboxes);
```

- Tiếp theo hệ thống gọi $input->getData() để lấy về toàn bộ data mà người dùng nhập trên form. Dữ liệu này dưới dạng mảng

- Hệ thống gọi $row->bind($data); để gán dữ liệu mà người dùng nhập trên form vào $row object. Lưu ý khi viết code tạo form, tên của các thẻ input trên form phải trùng với tên của các trường trong bảng để lưu dữ liệu (mà người dùng nhập vào từ input)

- Hệ thống gọi $row->store(); để lưu dữ liệu vào database.

- Hệ thống gọi hàm afterStore. Việc gọi hàm này cho phép các model class cụ thể thực hiện các sử lý tiếp theo nếu cần thiết sau khi dữ liệu chính đã được lưu vào trong database.






