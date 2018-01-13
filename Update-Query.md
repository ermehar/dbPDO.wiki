## Update Query
Before call where method (Described below) for create where condition part of the update query. Below is the example for update method:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$updatedata = array("name"=>"Yash", "password"=>"newpass");
$tablename = 'emp';
$dbPDO->where("email", "yash@localhost.com");
$up = $dbPDO->update($tablename, $updatedata);
if($up){ echo "Update Success"; }
else{ echo "Failed"; }
?>
```