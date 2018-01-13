## Initialization
First import library (dbPDO.php) into your project, and include file dbPDO.php. 
```
<php require('dbPDO.php'); ?>
```
After that, create a new instance of the class.
```
<php $dbPDO = new dbPDO($host, $dbname, $dbuser, $dbpass); ?> 
```
By using the object $dbPDO you can call available methhods described below. Above $host, $dbname, $dbuser, $dbpass are the variables relates to database Host, Database Name, Database User and Password of database user repectively. 