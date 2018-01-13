## Select Single Query

Select single query returns single record in array format from the table. Single query can be work with where condition. Below is the example to select single records from emp table.
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$records = $dbPDO->getOne($tablename);
print_r($records);
?>
```