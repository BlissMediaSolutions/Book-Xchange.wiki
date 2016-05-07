##### Below is the folder & file listing for the project, with a description of what each file does.
  
###
* account.html
* buy.html
* index.html
* license.md   
  The license under which the code is made available. (GPL2)
* login.html
* ReadMe.md   
  ReadMe file for the Project's Repo on GitHub
* register.html
* sell.html

#####/css
* bootstrap.css
* bootstrap.css.map
* bootstrap.min.css


##### /database
* book.sql  
  SQL script for creating the database, tables, fields & relationships.  (designed for MySQL / MariaDD)

##### /fonts


##### /js


##### /php
* book.php    
  Create's the Book Class object
* dbase.php    
  Creates the Dbase Class,  performs all database queries.  Inhertied by Book & Student Classes.
* register.php
  Called by register.html & handles JSON calls.  Creates Student Object to register student
* settings.php     
  The basic database connection variables. (Host, User, Password & Database)
* student.php
  Create's the Student Class object
   
   
##### /tests
* StudentTest.php   
  Unit Test for the PHP Student Class