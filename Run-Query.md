## Run Query

runQuery() method use to run any select query statement. Below is the example of runQuery():-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$query = 'SELECT `name` FROM `emp` WHERE `id`=5';
$records = $dbPDO->runQuery($query);
print_r($records);
?>
```