![List Items](https://user-images.githubusercontent.com/977664/89116682-2acbd700-d4c1-11ea-854c-b5a8314cde99.png)

Thông thường đối với view hiển thị danh sách bản ghi từ cở sở dữ liệu (từ một hoặc nhiều bảng), ta sẽ cần có một Model class để lấy về dữ liệu về để hiển thị. Model class này cần extends RADModelList class.

Trong trường hợp đơn giản: chỉ hiển thị dữ liệu từ một bảng, không có thêm filter nào ngoài các filter mặc địch (search, filter access, filter state), chúng ta không cần tạo model class. Hệ thống sẽ sử dụng RADModelList mặc định.

## Các xử lý thường gặp khi làm việc với model list

1. Định nghĩa class

```php
class TrainingModelItems extends RADModelList
{
    
}
```

2. Override __construct method

- Thông thường ta cần override __construct method khi cần định nghĩa thêm model states (bên cạnh các state mặc định filter_search, filter_access, filter_state). 
- Vậy model states là gì? Hiểu một cách đơn giản, model states giúp ta lưu giá trị mà người dùng nhập hoặc chọn cho các filters được hiển thị trên view. Khi bạn định nghĩa một state, hệ thống sẽ tự động lưu giá chị mà người dùng nhập/chọn cho state đó (ở trên form). Sau đó, ta có thể truy cập vào giá trị của các states này để viết câu truy vấn where để lọc ra dữ liệu phù hợp với filter.
```php
public function __construct($config = [])
{
		parent::__construct($config);

		$this->state->insert('filter_category_id', 'int', 0);
}
```

Như trong ví dụ trên, ta thêm 1 state mới (filter_category_id) để lưu giá trị người dùng chọn cho category filter (chọn một category sẽ hiển thị các items thuộc về category đó). Gọi $this->state->insert để thêm 1 state mới với 3 tham số:
+ name: Chứa tên của state. Quy ước bắt đầu với filter_ . Name của state phải trùng với name của thể input/select trên form để hệ thống có thể tự động lưu giá trị người dùng chọn/nhập trên form vào state
+ Tham số thứ 2 là kiểu dữ liệu. Các giá trị hay dùng là int (kiểu số nguyên), string (kiểu chuỗi), float (kiểu số thập phân). 
+ Tham số thứ 3 là giá trị mặc định của state (khi người dùng mới truy cập vào view/form và chưa chọn/nhập giá chị cho filter)

Sau khi thêm state như vậy, trong bất kỳ hàm nào của model class, chúng ta có thể lấy về giá trị của state đó (do người dùng chọn). Ví dụ:

```php

if ($this->state->filter_category_id)
{
       $where->where('tbl.category_id = ' . $this->filter_category_id);    
}
```

3. Override các hàm build query để lấy về dữ liệu

Lấy ví dụ về view items trong com_training, câu SQL để lấy về dữ liệu có dạng:

SELECT tbl.*, c.title AS category_title
FROM #__training_items AS a
LEFT JOIN #__training_categories AS c ON tbl.category_id = c.id
WHERE tbl.category_id = 1

Để thuận tiện cho việc build câu truy vấn, RADModelList sử dụng các hàm khác nhau để build câu truy vấn, mỗi hàm build một phần của câu truy vấn:

- Hàm đầu tiên **buildQueryColumns** dùng để build mệnh đề SELECT cho câu query (thông qua $query->select method). Mặc định, hệ thống sẽ lấy toàn bộ các columns từ bảng đang làm viêc - gắn liền với view). Nếu bạn muốn lấy thêm các column từ bảng khác, bạn sẽ phải viết thêm code cho hàm này, ví dụ:

```php
protected function buildQueryColumns(JDatabaseQuery $query)
{
		$query->select('c.title AS category_title');

		return parent::buildQueryColumns($query);
}
```

Lưu ý sau khi viết thêm code để lấy thêm column mới (category title trong trường hợp này), bạn phải gọi return parent::buildQueryColumns($query); để hệ thống lấy thêm tất cả các cột trong bẳng chính nữa.


- Hàm thứ 2 **buildQueryJoins** dùng để build mệnh để JOIN cho câu query. Thông thường nếu view đang viết chỉ hiển thị dữ liệu từ một bảng thì ta không phải làm gì cả. Nhưng nếu cần lấy dữ liệu từ bảng khác, ta phải viết code cho hàm này để join bẳng chính (alias tbl với bảng mà ta cần lấy thêm dữ liệu)

```php
protected function buildQueryJoins(JDatabaseQuery $query)
{
		$query->leftJoin('#__training_categories AS c ON tbl.category_id = c.id');

		return parent::buildQueryJoins($query);
}
```

- Hàm thứ 3 **buildQueryWhere** dùng để build mệnh đề WHERE cho câu query. Mặc định, hệ thống đã giúp ta build mệnh đề where để filter cho records thỏa mãn các tiêu chí mà người dùng: Nhập trên search box, người dùng chọn access level hoặc published status. Nếu chúng ta có thêm các filter khác, ta phải override buildQueryWhere method. Ví dụ trong view items của com_training, mình thêm 1 filter cho phép người dùng chọn category và khi 1 category được chọn, hệ thống chỉ show các items thuộc category đó. 

```php
protected function buildQueryWhere(JDatabaseQuery $query)
{    
       if ($this->state->filter_category_id)
		{
			$query->where('category_id = ' . $this->state->filter_category_id);
		}

		return parent::buildQueryWhere($query);
}
```

Lưu ý là sau khi thêm các $query->where để thêm các điều kiện mà ta muốn, ta phải gọi return parent::buildQueryWhere($query); để hệ thống thêm các mệnh đề where khác (từ các filter mặc định như đã đề cập ở trên)


- Hàm thứ 4 là **buildQueryGroup** đùng để build mệnh đề GROUP BY của câu query. Nếu trong cậu query bạn đang build cần mệnh đề GROUP BY, bạn sẽ phải thêm hàm này trong model class mà bạn đang xây dựng. Lưu ý là sau khi thêm mệnh đề GROUP BY, cuối hàm bạn nên thêm lệnh return $this; hoặc tốt nhất gọi return parent::buildQueryGroup($query);

```php
protected function buildQueryGroup(JDatabaseQuery $query)
{
		$query->group('tbl.id');
    
       return parent::buildQueryOrder($query);
}
```

- Hàm thứ năm là **buildQueryOrder** dùng để build mệnh đề ORDER BY của câu query. Thông thường, hệ thống đã tự động order records dựa trên tiêu chí người dùng chọn rồi (click vào column muốn sort data theo) nên bạn sẽ không phải customize. Nhưng thỉnh thoảng bạn có thể cần override hàm này (thông thường đối với các view hiển thị danh sách items ngoài frontend)

```php
protected function buildQueryOrder(JDatabaseQuery $query)
{
    $query->order('tbl.title');
    
    return $this;    
}
```
Lưu ý trong trường hợp buildQueryOrder, nếu bạn muốn order records theo tiêu chí của riêng bạn thì không cần gọi return parent::buildQueryOrder nữa, chỉ return $this thôi.