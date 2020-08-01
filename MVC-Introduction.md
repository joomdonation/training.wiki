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