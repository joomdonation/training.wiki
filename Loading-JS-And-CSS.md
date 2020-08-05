Để load css và javascript file, chúng ta sử dụng code như sau:

```php
$document = JFactory::getDocument();
$document->addStyleSheet(JUri::root(true) . '/media/com_training/assets/css/style.css');
$document->addScript($rootUri . '/media/com_training/assets/js/training.js');
```