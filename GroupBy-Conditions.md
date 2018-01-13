## GroupBy Conditions

groupBy() method used to create GROUP BY part of the select query. Below is the example to select records group by name.
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->groupBy("name");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```