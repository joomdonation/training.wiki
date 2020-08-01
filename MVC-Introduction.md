Introduction about MVC, and how it works in Joomla

# Controller

- Thông thường 1 component sẽ có nhiều controller. Các controller được lưu trong cùng 1 thư mục controller.

- Base controller được lưu ở file controller.php. Thông thường controller này chỉ có hàm display dùng để hiển thị 1 view. Ở backend, base controller thường extends RADControllerAdmin class. Ở frontend, base controller thường chỉ extend RADController. 

- Sub-controllers: Mỗi đối tượng chúng ta quản lý thường được gắn với một sub-controller. Chẳng hạn nếu chúng ta có chức năng quản lý categories (hiển thị danh sách, thêm, sửa, xóa, publish/unpublish), chúng ta sẽ có category controller. Tương tự cho quản lý products, chúng ta sẽ có product controller, quản lý items chúng ta có item controller.

## Quy tắc đặt tên

- Tên của controller bao giờ cũng là số ít. Chẳng hạng product controller (product.php), item controller (item.php), category controller (category.php)
- Mỗi controller là 1 class. Thên của class được đặt theo quy tắc ComponentnameControllerSubcontroller. Ví dụ:

```php
// Base controller
class TrainingController extends RADController
{
}

// Category controller
class TrainingControllerCategory extends TrainingController
{

}

// Product controller
class TrainingControllerProduct extends TrainingController
{
}
```

Nhìn vào code ở trên, ta có thể thấy base controller có tên class được đặt theo quy tắc ComponentnameController. Các sub-controllers được đặt theo quy tắc ComponentnameControllerSubcontrollername. Các sub-controllers đều extends base controller.

## Biến task

Như đã đề cập ở trên, trong 1 component sẽ có nhiều controller. Mỗi controller là 1 class với nhiều hàm khác nhau. Vậy câu hỏi đặt ra là hệ thống sẽ thực hiện hàm nào của controller nào? Câu trả lời là thông qua giá trị của biến task (có thể truyên trực tiếp thông qua GET hoặc thông qua POST - với một biến hidden):

+ Nếu giá trị của biến task empty, hệ thống sẽ thực hiện hàm display của base controller. Trong trường hợp này, một view nào đó sẽ được hiển thi. Ví dụ: index.php?option=com_training&view=categories, hệ thống sẽ hiển thị view category của component com_training. index.php?option=com_training&view=item&id=1 sẽ hiển thị view item của com_training.

+ Nếu biến task có giá trị (và không bao gồm .), hệ thống sẽ thực hiện hàm có tên trùng với giá trị của biến task trong base controller. Ví dụ index.php?option=com_training&task=store_data sẽ thực hiện hàm store_data trong base controller. index.php?option=com_training&task=process_sending_email sẽ thực hiện hàm process_sending_email trong base controller.

+ Nếu biến task có giá trị bao gồm dấu ., hệ thống sẽ thực hiện 1 hàm trong subcontroller. Phần phía trước dấu . là tên của controller, phần phía sau dấu . là tên của hàm cần thực hiện. Ví dụ index.php?option=com_training&task=category.delete_selected_categories sẽ thực hiện hàm delete_selected_categories trong category controller.

## Các hàm hay được dùng trong controller

**getModel()**: Hàm này sẽ trả về một model object. Khi gọi hàm getModel, ta có thể truyền tên của model chúng ta cần lấy về. Chẳng hạn, trong hàm save_category của category controller, ta có thể gọi:

```php

// Trả về category model
$model = $this->getModel('category');

// Gọi hàm saveCategory của category model để lưu thông tin của category người dùng vừa thêm hoặc update
$model->saveCategory($this->input);

```

Trong trường hợp mình không truyền tên của model, hệ thống sẽ lấy về model trùng tên với controller. 
Chẳng hạn nếu gọi $model = $this->getModel(); trong category controller, hệ thống sẽ trả về category model.

**setRedirect()**: Hàm này dùng để set the URL mà user sẽ được redirect đến. Hàm này có 3 tham số, trong đó chỉ có tham số đầu tiên là required, các tham số còn lại là optional

- $url: URL người dùng sẽ được chuyển đến
- $msg: Message được hiển thị ở trang người dùng được chuyển đến
- $msgType: Type của message (info, warning, error)

Thông thường, hàm này sẽ được gọi sau khi một action nào đó được thực hiện. Ví dụ sau khi lưu category, 
hệ thống gọi hàm này để redirect người dùng đến trang hiển thị danh sách categories cùng với một message thông báo là category đã được lưu.

```php
class TrainingControllerCategory extends TrainingController
{
	public function save()
	{
		$model = $this->getModel();

		$model->store($this->input);

		$this->setRedirect('index.php?option=com_training&view=categories', 'Category ID :' . $this->input->getInt('id') . ' was successfully saved');
	}
}
```

**setMessage($text, $type = 'message')**: Hàm này dùng để set message sẽ được hiển thị (trong trường hợp mình không muốn truyền message trong hàm setRedirect ở trên. Trong hàm này, chỉ có tham số thứ nhất là required, tham số thứ 2 optional.

**getTask()**: Có một số trường hợp 2 task khác nhau (ví dụ save, apply) gọi đến cùng 1 hàm của controller (save). Để phân biệt task nào đang được thực hiện rồi redirect user đến trang phù hợp, ta có thể gọi hàm $this->getTask()

```php
$task = $this->getTask();

if ($task == 'save')
{
	// Save action, redirect users to list items page
	$this->setRedirect('index.php?option=com_training&view=categories');
}
else
{
	// Apply action, redirect users to edit item page so that they can make additional change to the item if needed
	$this->setRedirect('index.php?option=com_training&view=category&id=' . $this->input->getInt('id'));
}
```

## Các thuộc tính quan trọng của controller
**$this->input**: Đây là input object cho phép lấy về dữ liệu của request (GET + POST). Code hay dùng:

```php
$option    = $this->input->getCmd('option');
$view      = $this->input->getCmd('view');
$id        = $this->input->getInt('id'); // Trả về dữ liệu là kiểu số nguyên
$firstName = $this->input->getString('first_name'); // Trả về dữ liệu là kiểu chuỗi
$price     = $this->input->getFloat('price'); // Trả về dữ liệu là kiểu số thực
$comment   = $this->input->get('comment', '', 'raw'); // Trả về dữ liệu chính xác như người dùng nhập vào

// Lấy dữ liệu dạng mảng, sau đó convert toàn bộ các phần tử của mảng này sang integer
$cid      = $this->input->get('cid', [], 'array');
$cid      = JArrayHelper::toInteger($cid);

```
Đôi khi mình muốn lây toàn bộ dữ liệu từ 1 request, trường hợp đó ta có thể gọi **getData()** method của input object

```php
$data     = $this->input->getData(); // Trả về toàn bộ data của request (POST + GET)
$postData = $this->input->post->getData(); // Chỉ trả về toàn bộ data từ POST (ví dụ dữ liệu người dùng nhập trên form)
$getData  = $this->input->get->getData(); // Chỉ trả về toàn bộ data từ GET (dữ liệu truyền trên URL)
```

**$this->app**: Trả về application object. Thông thường có thể gọi $this->app->redirect('index.php?option=com_traning&view=items'); để redirect user đến 1 url nào đó. Cũng có thể dùng $this->app để send header response (phức tạp và ít dùng, chưa cần quan tâm)


# View

- View dùng để hiển thị dữ liệu. Thông thường url để hiện thị view có dạng: index.php?option=com_training&view=categories hoặc index.php?option=com_training&id=1....Trên URL, có 2 tham số bắt buộc: option (cho biết hệ thống cần hiển thị view tử component nào và view để quyết định view nào sẽ được hiển thị).

- Tất cả các view của componnet được lưu trong thư mục view (administrator/components/com_training/view). Mỗi view thông thường có 1 file html.php (view class) và một layout (default.php). Ví dụ view items gồm **administrator/components/com_training/view/items/html.php** (view class) và administrator/components/com_training/view/items/tmpl/default.php (layout)

- Vì vai trò của view là hiển thị dữ liệu nên phải có cái gì đó lấy dữ liệu về. Thông thường vỡi mỗi view sẽ có 1 có một model class găn liền với nó. Model class của view có thể được truy cập thông quan thuộc tính model của view class ($this->model) Khi cần hiển thị dữ liệu, view sẽ bảo: Đại ca model, em cần danh sách category, lấy về cho em nhé :D :

```php
$this->data = $data = $this->model->getData(); // Gọi đến hàm ->getData của model class tương ứng để lấy về dữ liệu
```

## Quy tắc đặt tên view class
Mỗi view class sử dụng tên class theo format ComponentnameViewViewnamHtml. Ví dụ:

```php
class TrainingViewItemsHtml extends RADViewList
{
}

class TrainingViewItemHtml extends RADViewItem
{
}

class TrainingViewItemConfiguration extends RADViewHtml
{
}
```

## Chọn loại class để kế thừa cho view
Nhìn vào sample code ở trên, ta có thể thấy có 3 base view class mà một view có thể extends RADViewList, RADViewItem, RADViewHtml. Vậy chọn lựa class nào để extends cho view class của bạn. Quy tắc là:

- Đối với view hiển thị danh sách các bản ghi (từ 1 hoặc nhiều bảng), ta sẽ extends RADViewList. Class này đã có code lấy về các thuộc tính cơ bản cần thiết để hiển thị danh sách các bản ghi: **$this->items** (danh sách các bản ghi cần hiển thị), **$this->state**  (chứa model states - giải thích sau), **$this->pagination** (chứa pagination object), **$this->lists** (chứa basic filter dropdown, $this->lists['filter_access'], $this->lists['filter_state']) 

Đối với view dạng này, chúng ta chỉ cần override hàm prepareView() để chuẩn bị thêm các dữ liệu khác để hiện thị trong layout. Ví dụ:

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

- Đối với view hiển thị thông tin 1 item (frontend) hoặc add/edit 1 item, ta sẽ extends RADViewItem. Class này đã có code lấy item cần được hiển thị hoặc add/edit hiện tại: **$this->item** (item cần hiển thị hoặc add/edit), **$this->state**  (chứa model states - giải thích sau), , **$this->lists** chứa basic select dropdown for an item: $this->lists['published'] (chọn published status của item Yes/No), $this->lists['access'] (hiển thị dropdown cho phép chọn Access Level cho 1 item), $this->lists['language'] cho phép chọn language cho item - đối với trường hợp site đa ngôn ngữ)

 Đối với view dạng này, chúng ta chỉ cần override hàm prepareView() để chuẩn bị thêm các dữ liệu khác để hiện thị trong layout. Ví dụ:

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

- Đối với các view còn lại (không phải hiển thị danh sách bản ghi, không phải hiển thị thông tin chi tiết 1 item hoắc add/edit item form), chỉ cần extend RADViewHtml. Trường hợp này, view class sẽ phải làm toàn bộ công việc lấy dữ liệu cần thiết để hiển thị view, set thành các thuộc tính của view class để hiển thị trong layout. Ví dụ:

```php
class TrainingViewItemHtml extends RADViewHtml
{
	public function display()
	{
		$this->item = $this->model->getData();

		parent::display();
	}
}
```

# Model

- Thông thường 1 component sẽ có nhiều model. Các model được lưu trong cùng 1 thư mục model.
- Trong một component, nếu như Controller có thể coi là kẻ điều khiển, phân công công việc, View là kẻ hiển thị (mông má, son phấn, trưng bày ra ngoài) thì Model có thể coi là một anh công nhân, người thực hiện các công việc chính. Thông thường, hoạt động của component được chia thành 2 loại:

+ Hiển thị thông tin. Trong trường hợp này, 1 view trong component sẽ được gọi để hiển thị dữ liệu nào đó. Ví dụ khi người dùng truy cập vào url index.php?option=com_training&view=items, hệ thống sẽ hiển thị các items được lưu trong cơ sở dữ liệu. Để hiển thị những items này, view cần có dữ liệu. Nhưng view không trực tiếp truy vấn database để lấy về dữ liệu nó muốn. Việc này nặng nhọc, em chỉ son phấn rồi trưng bày thôi :D, nên view sẽ bảo: Thằng Model kia, vào kho lấy ra các items cho chị để chị còn trưng bày. Code kiểu như:

```php
$this->data = $this->model->getData();
```
Trường hợp này, model sẽ truy vấn dữ liệu từ database, và trả về thông qua hàm getData(). Dữ liệu này được gán vào thuộc tính data của view. Sau đó trong file layout của view có thể truy cập đến dữ liệu này và hiển thị theo cách nó muốn thông qua $this->data. Tương tự cho các dữ liệu khác, tùy thuộc vào chức năng của từng view.

+ Thực hiện một hành động, ví dụ lưu thông tin của một bản ghi (thông tin này người dùng nhập trên form). Trường hợp này, khi người dùng nhập xong thông tin và click vào 1 button, 1 hàm trong controller sẽ được thực hiện (dựa trên giá trị của biến task). Chẳng hạn hàm save()

```php
class TrainingControllerCategory extends TrainingController
{
	public function save()
	{
		$model = $this->getModel();

		$model->store($this->input);

		$task = $this->getTask();

		if ($task == 'save')
		{
			// Save action, redirect users to list items page
			$this->setRedirect('index.php?option=com_training&view=categories');
		}
		else
		{
			// Apply action, redirect users to edit item page so that they can make additional change to the item if needed
			$this->setRedirect('index.php?option=com_training&view=category&id=' . $this->input->getInt('id'));
		}

		$this->setRedirect('index.php?option=com_training&view=categories', 'Category ID :' . $this->input->getInt('id') . ' was successfully saved');
	}
}	
```

Nhìn vào ví dụ trên, ta thấy khi lưu dữ liệu, Controller (anh chàng điều khiển) không trực tiếp thực hiện việc lưu trữ. Nó:

- Tạo ra $model object 
- Bảo với Model (dữ liệu đây, lưu vào cho Anh rồi thông báo cho anh kết quả)

Kiểu kiểu như vậy. Lưu trữ ra sao, như thế nào là việc của Model, controller chỉ cung câp dữ liệu đầu vào rồi yêu cầu Model thực hiện.

## Quy tắc đặt tên
- Thông thường, mỗi view có 1 model gắn liền với nó (model cung cấp dữ liệu cho view để hiển thị). Tuy nhiên, cũng có trường hợp model chỉ dùng để sử lý dữ liệu, và không liên quan đến view.

- Mỗi model là 1 class. Thên của class được đặt theo quy tắc ComponentnameModelName. Ví dụ:

```php
// Model cho chức năng thêm, sửa, xóa, publish, unpublish 1 item), về cơ bản là quản lý 1 item
class TrainingModelCategory extends RADModelAdmin
{
}

// Model cho chức năng hiển thị danh sách các items
class TrainingModelItems extends RADModelList
{
}

// Generic Model (thực hiện các tác vụ nào đó)
class TrainingModelItems extends RADModel
{

}
```

## Chọn loại class để kế thừa cho Model
Nhìn vào sample code ở trên, ta có thể thấy có 3 base Model class mà một model có thể extends: RADModelList, RADModelAdmin, RADModel. Vậy chọn lựa class nào để extends cho view model của bạn. Quy tắc là:

- Đối với Model gắn với view hiển thị danh sách các bản ghi (từ 1 hoặc nhiều bảng), ta sẽ extends RADModelList. Class này đã có các public method lấy về dữ liệu cần thiết cho view: getData() (trả về danh sách các bản ghi), getState() (trả về model state), getPagination() (trả pagination object). Đây là dữ liệu cần thiết nhất cho một view hiển thị danh sách các items (từ 1 hoặc nhiều bảng trong co sở dữ liệu)

- Đối với Model gắn với view hiển thị thông tin 1 item (frontend) hoặc add/edit 1 item, ta sẽ extends RADModelAdmin. Class này đã có các public method để thực hiện các action cần thiết đối với 1 item:

+ getData(): Trả về item đang cần được add/edit
+ store(): Lưu item đang được add/edit
+ delete(): Xóa các items khỏi database
+ publish(), unpublish(): Publish, unpublish items. 

- Đối với các trường hợp còn lại, model class chỉ cần extends RADModel class. Cần thực hiện thao tác gì, model chỉ việc viết các public methods tương ứng. Các public methods này có thể được gọi bởi controller hoặc view khi cần thiết.


## Các hàm thư viện hay dùng trong model
```php
$db = $this->getDbo(); // Hàm này trả về database object. Trong model, ta sử dụng hàm này thay vì $db = JFactory::getDbo(); như trong những nơi khác
$row = $this->getTable(); // Hàm này trả về một table object. Tùy thuộc vào model ta đang viết code mà table class tương ứng sẽ trả về (giải thích trực tiếp)
$row = $this->getTable('Item'); // Hàm này trả về 1 object của Item table class (TrainingTableItem). Khác với hàm phía trên, hàm này mình truyên tham số chỉ rõ loại table class mình muốn lấy về.

```


