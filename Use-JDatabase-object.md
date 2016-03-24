# Use $db object

```php
$db = JFactory::getDbo();
$query = $db->getQuery(true);

$db->setQuery($query);
$db->execute();

// Get list of records
$rows = $db->loadObjectList();

foreach($rows as $row)
{
     echo $row->name;
}

$row = $db->loadObject();

if ($row)
{
     echo $row->name;
}

$ids = $db->loadColumns();

var_dump($ids);
```

