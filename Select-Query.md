#Select Query

For select data from the table we have get() method. Below is the example how get() method works:- 

1) Select all records from database:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
2) Select records with where condition. Below is the example to select user whos id is 5:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->where("id", "5");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
3) Select records with sort by any column. Below is example to select records sort by id desc:-
```
<php
require('dbPDO.php');
$dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass);
$tablename = 'emp';
$dbPDO->orderBy("id", "desc");
$records = $dbPDO->get($tablename);
print_r($records);
?>
```
4) Select records with limit. Below is example to select limited 5 records only:-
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
5) Select records with limit and offset. Below is example to select limited 5 records only with offset 3:-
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