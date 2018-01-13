## Limit Conditions

limit() method used to create Limit part of the select query. Below is the examples how limit() method works.

1) Example to select limited 5 records only:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->limit(5);
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
2) Limit with offset. Below is example to select limited 5 records only with offset 3:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->limit(array(3,5));
$records = $dbPDO->get($tablename);
print_r($records);
?>
```