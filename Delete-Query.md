## Delete Query

Before call where method (Described below) for create where condition part of the update query. Below is the example for update method:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("email", "yash@localhost.com");
$del = $dbPDO->delete($tablename);
if($del){ echo "Delete Success"; }
else{ echo "Failed"; }
?>
```