## Where Method

The where() method is use for create where condition of the query. Where method works with operator, as well as without operator. If there is no any operator pass with where() method then Bydefault regular equal (==) operator will use. Below is the working of where()s method.

1) Without Pass the operator with where() method
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("email", "yash@localhost.com");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
2) With Pass the operator in where() method as third parameter. Available operators that can be use are <,>,=,<=,>=,<>
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", "10", ">");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
3) Create Between condition with where() method.
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", array("5", "10"), "BETWEEN");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
or
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", array ('BETWEEN' => array(5, 10)));
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
4) Create where condition with IN operator.
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", array(1, 5, 7, 9, 15), "IN");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
or
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", array("IN"=>array(1, 5, 7, 9, 15)));
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
5) Create or where condition with where() method.
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("email", "yash@localhost.com");
$dbPDO->orWhere("username", "yash");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```