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

1. $this->state

Như đã đề cập ở phần RADModelList, thông thường ở các view hiển thị danh sách các bản ghi, ta có các filter (search box cho phép nhập keywords để search, các dropdown filter như filter records by access level, filter records by published status....). Mỗi một filter như vậy thực tế là một thể input hoặc một select dropdown. Giá trị người dùng nhập vào (trường hợp searchbox) hoặc chọn (trường hợp dropdown) sẽ được lưu vào model state và có thể được truy cập thông qua thuộc tính state của view class:

- $this->state->filter_search: Chứa giá trị người dùng nhập vào searchbox
- $this->state->filter_state: Chứa giá trị người dùng chọn ở published status dropdown filter
- $this->state->filter_access: Chứa giá trị người dùng chọn ở Access Level dropdown filter

2. $this->pagination

Thuộc tính này chứa pagination object cho phén hiển thị pagination để người dùng có thể navigate đến các trang khác nhau để xem các bản ghi (trong trường hợp có quá nhiều bản ghi và không thể hiển thị hết trên cùng 1 trang)

3. $this->lists:

Thuộc tính này là một mảng. Mỗi phần tử của mảng thực chất là 1 filter dropdown. Nếu muốn thêm dropdown filter (như filter_category_id trong ví dụ trên), ta cũng lưu cái dropdown filter đấy vào thành 1 phần tử của mảng $this->lists. Về cơ bản, tất cả các filters sẽ được tạo (sử dụng hàm JHtml::_('select.genericlist'); và chứa trong $this->lists

Sau khi các dropdown filters này được tạo, ở bên file layout (file chứa code hiển thị dữ liệu, chúng ta chỉ việc sử dụng lệnh echo để hiển thị các dropdown filter này)

```php
echo $this->lists['filter_category_id'];
echo $this->lists['filter_access'];
echo $this->lists['filter_state'];
```






