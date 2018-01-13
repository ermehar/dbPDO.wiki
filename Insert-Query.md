## Insert Query
For insert you need table and data to insert into the table. Below is the example for insert method:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$insertdata = array("name"=>"Yash", "email"=>"yash@localhost.com", "password"=>"newpass");
$tablename = 'emp';
$empid = $dbPDO->insert($tablename, $insertdata);
if($empid){ echo "Data Inserted"; }
else{ echo "Failed"; }
?>
```