## Install MySql
```
$ brew install mysql
```
## Configuration
#### Homebrew
* Install **brew services**  : `$ brew tap homebrew/services`
* Load and start the MySQL service : `$ brew services start mysql`.   	  
* Check of the MySQL service has been loaded : `$ brew services list`
* Verify the installed MySQL instance : `$ mysql -V`.

#### MySQL Admin
```
$ mysqladmin -u root password 'yourpassword'
```

## Start MySQL Server
```
$ mysql.server start
```
```
$ mysql.server stop
```
```
$ mysql.server status
```

## MySQL DB Client Command
1. **Start mysql client**
```
$ mysql -u root
```
2. **Show Databases**
```
$ show databases;
```
3. **Create Databases**
```
$ create database dbName;
```
```
$ drop database DatabaseName;
```
4. **Use Database**
```
$ use DatabaseName;
```
5. **Create Tables**
```
$ create table tableName({columnName type,...});
```
6. **Show Tables**
```
$ show tables;
```
7. **Describe Tables**
```
$ describe tableName;
```
8. **Alter Tables**
```
$ alter table tableName {add columnName type,...};
```
```
$ alter table tableName {drop column columnName,...};
```
9. **Insert Data into Table**
```
$ insert into tableName values (...);
```
10. **Select Command**
```
$ select * from tableName;
```
11. **Delete Records**
```
$ delete from tableName where CONDITION;
```
12. **Update Data in a Table**
```
$ update tableName set columnName = value where CONDITION;
```
13. **Truncate a Table** to delete entire content of table
```
$ truncate table tableName;
```

* **Check Port Number**
```
mysql> SHOW GLOBAL VARIABLES LIKE 'PORT';
```

* **Check Database location**
```
mysql> select @@datadir;
```
It's stored @ `/usr/local/var/mysql/`


## Import & Export Database

* **Export MySQL database**
```
$ mysqldump -u username -p database_name > data-dump.sql
```

* **Import MySQL database**
```
mysql> CREATE DATABASE new_database;
$ mysql -u username -p new_database < data-dump.sql
```