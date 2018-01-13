## OrderBy Conditions

orderBy() method used to create order condition part the select query. Below is the example to select records order by name ascending
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->orderBy("name", "asc");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```