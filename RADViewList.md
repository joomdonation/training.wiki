Kết hợp với RADModelList, RADViewList cho phép bạn viết 1 view để hiển thị danh sách các bản ghi từ 1 hoặc nhiều tables trong cở sở dữ liệu. Below is a sample class which extends RADViewList

```php
class TrainingViewItemsHtml extends RADViewList
{
	protected function prepareView()
	{
		parent::prepareView();

		$db    = JFactory::getDbo();
		$query = $db->getQuery(true);
		$query->select('id, title')
			->from('#__training_categories')
			->where('published = 1')
			->order('title');
		$db->setQuery($query);

		$options                           = array();
		$options[]                         = JHtml::_('select.option', '0', JText::_('TRAINING_SELECT_CATEGORY'), 'id', 'title');
		$options                           = array_merge($options, $db->loadObjectList());
		$this->lists['filter_category_id'] = JHtml::_('select.genericlist', $options, 'filter_category_id', ' onchange="submit();" ', 'id', 'title', $this->state->filter_category_id);
	}
}
```

# Các thuộc tính quan trọng của một class extends từ RADViewList

**1. $this->state**

Như đã đề cập ở phần RADModelList, thông thường ở các view hiển thị danh sách các bản ghi, ta có các filter (search box cho phép nhập keywords để search, các dropdown filter như filter records by access level, filter records by published status....). Mỗi một filter như vậy thực tế là một thể input hoặc một select dropdown. Giá trị người dùng nhập vào (trường hợp searchbox) hoặc chọn (trường hợp dropdown) sẽ được lưu vào model state và có thể được truy cập thông qua thuộc tính state của view class:

- $this->state->filter_search: Chứa giá trị người dùng nhập vào searchbox
- $this->state->filter_state: Chứa giá trị người dùng chọn ở published status dropdown filter
- $this->state->filter_access: Chứa giá trị người dùng chọn ở Access Level dropdown filter

**2. $this->items**

Thuộc tính này chứa danh sách các bản ghi sẽ được hiển thị (các bản ghi này được lấy từ database dưới sự trợ giúp của model tương ứng với view - extends RADModelList class)

**3. $this->pagination**

Thuộc tính này chứa pagination object cho phén hiển thị pagination để người dùng có thể navigate đến các trang khác nhau để xem các bản ghi (trong trường hợp có quá nhiều bản ghi và không thể hiển thị hết trên cùng 1 trang)

**4. $this->lists:**

Thuộc tính này là một mảng. Mỗi phần tử của mảng thực chất là 1 filter dropdown. Nếu muốn thêm dropdown filter (như filter_category_id trong ví dụ trên), ta cũng lưu cái dropdown filter đấy vào thành 1 phần tử của mảng $this->lists. Về cơ bản, tất cả các filters sẽ được tạo (sử dụng hàm JHtml::_('select.genericlist'); và chứa trong $this->lists

Sau khi các dropdown filters này được tạo, ở bên file layout (file chứa code hiển thị dữ liệu, chúng ta chỉ việc sử dụng lệnh echo để hiển thị các dropdown filter này)

```php
echo $this->lists['filter_category_id'];
echo $this->lists['filter_access'];
echo $this->lists['filter_state'];
```

# Các hàm bạn thường phải override khi làm việc với RADViewList

1. Hàm **prepareView**

- Thông thường bạn phải override hàm này khi cần chuẩn bị thêm dữ liệu cho view, chẳng hạn trong view items, ngoài các filter mặc định, ta cần thêm code đề build filter categories cho phép người dùng chọn 1 category và hệ thống sẽ hiển thị các items thuộc category đó. Khi override hàm này, nhớ gọi parent::prepareView(); trước để hệ thống tự chuẩn bị các dữ liệu cơ bản đầu tiên của view ($this->state, $this->pagination, $this->items, $this->lists)

2. Hàm **addToolbar**

![Toolbar buttons](https://user-images.githubusercontent.com/977664/89120240-fc5cf480-d4de-11ea-953a-7d6599bce2e8.png)

- Hàm addToolbar tạo ra các toolbar buttons cho phép người dùng click vào để Add, Edit, Delete, Publish, Unpublish các items (đang được hiển thị trong view hiện tại). 

- Đôi khi bạn muốn bên cạnh các buttons mặc định đó, có thêm các buttons cho chức năng khác. Chẳng hạn, có thêm 1 Export button cho phép export dử liệu ra 1 file Excel, khi đó bạn phải override hàm addToolbar (lí do là vì hàm addToolbar chỉ hiển thị các button mặc định thôi)

```php
protected function addToolbar()
{
	parent::addToolbar(); // Gọi hàm này để hệ thống tự động thêm các button New, Edit, Publish, Unpublish, Delete vào toolbar

	JToolbarHelper::custom('export', 'download', 'download', 'Export', false); // Thêm button export
}
```

# Khi nào không cần tạo view class ?

Trong một số trường hợp đơn giản khi bạn chỉ cần thị dữ liệu mà:

- Không cần thêm filter
- Không cần thêm toolbar buttons
- Và không cần dữ liệu nào khác để hiển thị data)

(Ví dụ khi bạn chỉ cần hiển thị data từ 1 table)

bạn sẽ không cần định nghĩa view class (không cần file html.php trong view). Hệ thống thư viện đủ thông mình để lấy về các dữ liệu cần thiết cho bạn ($this->items, $this->state, $this->lists, $this->pagination) và công việc của bạn chỉ là viết code trong file layout để hiển thị dữ liệu theo cách bạn muốn. Đấy là lí do bạn thấy trong một số trường hợp, bạn thấy trong view không có view class.