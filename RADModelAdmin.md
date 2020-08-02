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
protected function beforeStore($row, $input, $isNew)
{
	// Lấy dữ liệu từ checkboxes (do người dùng chọn)
	$checkboxes = $input->get('checkboxes', [], 'array');
	// Sử dụng hàm implode để có dữ liệu của các checkbox được chọn cách nhau = dấu ,
	$checkboxes = implode(',', $checkboxes);
	// Store lại input. Lúc này, dữ liệu của field checkboxes đã ở dạng string, và có thể lưu vào database)
	$input->set('checkboxes', $checkboxes);
}
```

- Tiếp theo hệ thống gọi $input->getData() để lấy về toàn bộ data mà người dùng nhập trên form. Dữ liệu này dưới dạng mảng

- Hệ thống gọi $row->bind($data); để gán dữ liệu mà người dùng nhập trên form vào $row object. Lưu ý khi viết code tạo form, tên của các thẻ input trên form phải trùng với tên của các trường trong bảng để lưu dữ liệu (mà người dùng nhập vào từ input)

- Hệ thống gọi $row->store(); để lưu dữ liệu vào database.

- Hệ thống gọi hàm afterStore. Việc gọi hàm này cho phép các model class cụ thể thực hiện các sử lý tiếp theo nếu cần thiết sau khi dữ liệu chính đã được lưu vào trong database.

## Các hàm thương override khi sử dụng RADModelAdmin trong quá trình add/edit item

**1. Hàm initData**
Đôi khi mình cần phải override hàm này để thay đổi giá trị mặc định cho 1 trường nào đó khi thêm mới một bản ghi. Ví dụ

```php
protected function initData()
{
	parent::initData();

	$this->data->published = 0;
	$this->data->access    = 4;
}
```
Với đoạn code vừa rồi, trường published khi thêm mới sẽ được set thành No (thay vì Yes như mặc định), trường access sẽ có giá trị = 4 (thay vì = 2 , Public acess level như mặc định)

**2. Hàm beforeStore($row, $input, $isNew)**

```php
/**
 * Give a chance for child class to pre-process the data
 *
 * @param $row
 * @param $input
 * @param $isNew bool
 */
protected function beforeStore($row, $input, $isNew)
{

}
```

Như trong ví dụ ở trên, hàm này dùng để chuẩn bị dữ liệu trước khi dữ liệu được lưu vào database. Nó cũng có thể được sử dụng để upload file, resize image... nếu cần thiết.

**3. Hàm afterStore($row, $input, $isNew)**

Hàm này thường được sử dụng để sử lý thêm các thao tác cần thiết sau khi dữ liệu chính (của item) đã được lưu vào database. Chẳng hạn đây là một hàm sử lý trường hợp thêm 1 coupon và coupon code có thể được assign vào nhiều plans trong Membership Pro. Có thể bỏ qua nội dung của hàm này nếu nó quá phức tạp, quan trọng là nắm được ý tưởng sử lý dữ liệu

```php
protected function afterStore($row, $input, $isNew)
{
	$db    = $this->getDbo();
	$query = $db->getQuery(true);

	$planIds = $input->get('plan_id', [], 'array');

	if (empty($planIds) || $planIds[0] == 0)
	{
		$row->plan_id = 0;
	}
	else
	{
		$row->plan_id = 1;
	}

	$row->store(); // Store the plan_id field

	if (!$isNew)
	{
		$query->delete('#__osmembership_coupon_plans')
			->where('coupon_id = ' . $row->id);
		$db->setQuery($query);
		$db->execute();
	}

	if ($row->plan_id != 0)
	{
		$query->clear();

		for ($i = 0, $n = count($planIds); $i < $n; $i++)
		{
			$planId = $planIds[$i];

			if ($planId > 0)
			{
				$query->values("$row->id, $planId");
			}
		}

		$query->insert('#__osmembership_coupon_plans')
			->columns('coupon_id, plan_id');
		$db->setQuery($query);

		$db->execute();
	}
}
```

**3. Hàm beforeDelete($cid)**

```php
/**
 * Give a chance for child class to pre-process the delete. For example, delete the relation records
 *
 * @param   array  $cid  Ids of deleted record
 */
protected function beforeDelete($cid)
{

}
```

Hàm này có thể được gọi trước khi hệ thống tiến hành xóa các bản ghi trong cơ sở dữ liệu. Chúng ta có thể sử dụng nó để viết code:

- Xóa dữ liệu từ các bảng phụ thuộc trước
- Hoặc trong trường hợp dữ liệu đang cần xóa có file attachment, chúng ta có thể xóa file liên quan đến những bản ghi này trước khi thực sự xóa dữ liệu khỏi database

**4. Hàm afterDelete($cid)**

```php
/**
 * Give a chance for child class tp post-process the delete. For example, delete the relation records
 *
 * @param   array  $cid  Ids of deleted record
 */
protected function afterDelete($cid)
{

}
```

Hàm này được gọi sau khi dữ liệu (cho bảng chính) đã được xóa. Chúng ta có thể sử dụng nó để viết code xóa dữ liệu trong các bảng liên quan nếu cần thiết.

**5. Hàm beforePublish($cid, $state)**
```php
protected function beforePublish($cid, $state)
{

}
```

Hàm này được gọi trước khi hệ thống thực hiện publish/unpublish items.

**5. Hàm afterPublish($cid, $state)**
```php
/**
 * Give a chance for child class to post-process the publish.
 *
 * @param   array  $cid
 * @param   int    $state
 */
protected function afterPublish($cid, $state)
{

}
```

Hàm này được gọi sau khi hệ thống đã thực hoàn thành publish/unpublish các items.