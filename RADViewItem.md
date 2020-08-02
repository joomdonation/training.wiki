Kết hợp với RADModelAdmin, RADViewItem cho phép bạn viết 1 view để hiển thị form để người dùng add/edit 1 item (category, product, event...). Below is a sample class which extends RADViewItem 

```php
class TrainingViewItemHtml extends RADViewItem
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

		$options                    = array();
		$options[]                  = JHtml::_('select.option', '0', JText::_('TRAINING_SELECT_CATEGORY'), 'id', 'title');
		$options                    = array_merge($options, $db->loadObjectList());
		$this->lists['category_id'] = JHtml::_('select.genericlist', $options, 'category_id', '', 'id', 'title', $this->item->category_id);
	}
}
```

# Các thuộc tính quan trọng của một class extends từ RADViewItem

**1. $this->item**

Thuộc tính này chứa thông tin của item đang được add/edit. Bạn có thể truy cập đến thông tin của từng trường trong bản ghi, ví dụ $this->item->id, $this->item->title, $this->item->published.....

**2. $this->lists:**

Thuộc tính này là một mảng. Mỗi phần tử của mảng thực chất là 1 select dropdown. Nếu muốn thêm dropdown (như category_id trong ví dụ trên), ta cũng lưu cái dropdown đấy vào thành 1 phần tử của mảng $this->lists. Về cơ bản, tất cả các dropdown sẽ được tạo (sử dụng hàm JHtml::_('select.genericlist'); và chứa trong $this->lists

Sau khi các dropdown này được tạo, ở bên file layout (file chứa code hiển thị dữ liệu, chúng ta chỉ việc sử dụng lệnh echo để hiển thị các dropdown filter này). Mặc định chúng ta có sẵn $this->lists['access'] (select dropdown cho phép chọn access level cho item), $this->lists['published'] cho phép chọn status của item (published, unpublished), có thể là $this->lists['language'] cho phép chọn language cho item (trong trường hợp site đa ngôn ngữ)

```php
echo $this->lists['category_id'];
echo $this->lists['access'];
echo $this->lists['state'];
```

# Các hàm bạn thường phải override khi làm việc với RADViewItem

1. Hàm **prepareView**

- Thông thường bạn phải override hàm này khi cần chuẩn bị thêm dữ liệu cho view, chẳng hạn trong view item ở trên, ngoài các select drodown  mặc định, ta cần thêm code đề build select dropdown cho phép người dùng chọn category cho item. Khi override hàm này, nhớ gọi parent::prepareView(); trước để hệ thống tự chuẩn bị các dữ liệu cơ bản đầu tiên của view ($this->item, $this->lists)

# Khi nào không cần tạo view class ?

Trong một số trường hợp đơn giản khi bạn chỉ cần thị form cho phép add/edit item:

- Không cần thêm một select dropdown nào (không cần thêm dữ liệu vào biến $this->lists
- Và không cần dữ liệu nào khác để hiển thị form)

bạn sẽ không cần định nghĩa view class (không cần file html.php trong view). Hệ thống thư viện đủ thông mình để lấy về các dữ liệu cần thiết cho bạn ($this->item, $this->lists) và công việc của bạn chỉ là viết code trong file layout để hiển thị dữ liệu theo cách bạn muốn. Đấy là lí do bạn thấy trong một số trường hợp, bạn thấy trong view không có view class.