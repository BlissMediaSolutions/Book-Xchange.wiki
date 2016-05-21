##### Below is the folder & file listing for the project, with a description of what each file does.
  
###
* account.html
  Account information and user profile page.
* buy.html
  Buy/Search page.
* index.html
  Home page.
* license.md   
  The license under which the code is made available. (GPL2)
* login.html
  Page where users can log in.
* phpunit.xml   
  Used by Travis CI to run Unit Tests
* ReadMe.md   
  ReadMe file for the Project's Repo on GitHub
* register.html
  Page where users may register.
* sell.html
  Page where users may list their books.
* .travis.yml   
  Used by Travis CI for build process
* karma.conf.js
Configuration for the front-end unit testing.

#####/css
* bootstrap.css
* bootstrap.css.map
* bootstrap.min.css


##### /database
* book.sql  
  SQL script for creating the database, tables, fields & relationships.  (designed for MySQL / MariaDD)

##### /fonts


##### /js
* angular.min.js    
  AngularJS framework.
* book.js    
  Book controller, handles book functionality, adding, reading, searching.
* bootstrap.min.js    
  BootStrap framework functions.
* html5shiv.js    
  Support for older versions of IE.
* jquery.min.js    
  jQuery functions.
* user.js    
  User controller, handles login and user functionality, registration, login and logout.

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
* BookTest.php   
  Unit Test for the PHP Book Class
* StudentDbaseTest.php   
  Unit Testing the database calls of the Student class.
* phpunit.xml   
  Used for Unit Testing the Database on the LAMP stack.

#####/node_modules
Contains various node.js dependencies and files used for front-end unit testing.

#####/img
* header.jpg
Header image shown on the home page.