# Use $db object

```php
$db = JFactory::getDbo();
$query = $db->getQuery(true);

$db->setQuery($query);

$db->execute();

$rows = $db->loadObjectList();

$ids = $db->loadColumns();
```