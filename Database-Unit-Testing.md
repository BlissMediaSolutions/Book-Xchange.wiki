Database Unit testing is performed via the PHPUnit framework.
While its quite common to utilize an autoloader to preload all required PHP Class files, for this purpose we haven't bothered as we aren't dealing with many Classes.

The Database Unit Test assumes your Database is empty, & utilizes a virtual Dataset during operations, contained within an XML file.

To perform the Unit Test, login to Bash on your Web Server.   
Then go to the root of the Hard disk via: `cd /..`   
Then go to the folder with the Book Xchange website via: `cd var/www/Book-Xchange`   
If your unsure of your current folder at any time, just type: `ls -al`

Once in the Web Site folder, you'll need to create the XML file based on the Empty Database;   
`mysqldump --xml -t -u root --password=[password] BOOKXCHANGE > file.xml`   
And replace `[password]` with your MySQL password.
 Then you just need to simply run;   
`phpunit tests/StudentDbaseTest` where StudentDbaseTest is the name of your Database Unit Test Class.