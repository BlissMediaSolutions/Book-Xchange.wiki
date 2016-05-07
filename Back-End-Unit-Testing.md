Back-End Unit testing is performed via the PHPUnit framework.
While its quite common to utilize an autoloader to preload all required PHP Class files, for this purpose we haven't bothered as we aren't dealing with many Classes.

To perform the Unit Test, login to Bash on your Web Server.   
Then go to the root of the Hard disk via: `cd /..`   
Then go to the folder with the Book Xchange website via: `cd var/www/Book-Xchange`   
If your unsure of your current folder at any time, just type: `ls -al`

Once in the Web Site folder, you need to simply run;   
`phpunit tests/StudentTest` where StudentTest is the name of your Test Unit Class.   
   
If your Unit test fails, then you would expect to see something like this.  Note: if any tests fails, then PHPUnit will stop executing and not finish running thru all the tests.
[[resources/Unit Test Student failed.jpg]]
   
If your Unit tests complete successfully, then you would expect to see something like this;
[[resources/Unit Test Student Passed.jpg]]

