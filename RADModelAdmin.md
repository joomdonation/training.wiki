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


