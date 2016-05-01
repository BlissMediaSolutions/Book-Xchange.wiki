Development and Testing of the project will be done on a TurnKey LAMP Stack Virtual Appliance.  This Virtual Appliance is a Debian OS, with Apache, MySQL & PHP preinstalled.  Below are the instructions for setting this up

##### - Note: This assumes familiarity & understanding with either VMware ESXi/Workstation/Player or Oracle Virtual Box.

1)	Firstly download the TurnKey LAMP Appliance (ova file) from here;   
https://www.turnkeylinux.org/download?file=turnkey-lamp-14.0-jessie-amd64.ova   
(this should be supported/compatible with VMWare or VirtualBox)

As this is a ‘Virtual Appliance’, you just need to ‘Open’ it (the Debain OS is preinstalled), with your Virtualization software.

2)	During Initial running, it will ask for Root & MySQL root passwords – enter passwords for these.

3)	During initial running it will ask for an API Key – skip this.

4)	During initial running it will ask to install ‘Security Updates’ – install these.
If it is unable to install the updates now (‘Unable to connect to Package archive’), we’ll install these later with the `turnkey-install-security-updates` via Bashcommand;

5)	If the Network Adapter reports as not being configured, click on ‘DHCP’, and try to get an IP Address.  If it fails to get an IP Address, check the Virtual Machine settings & make sure its in ‘Nat Mode’ and isn’t ‘Bridged’ (img: Example of VMWare machine settings) – then try DHCP again in the Virtual Appliance, and it should get an IP address.
Note:  this assumes your using an Ethernet Cable, as it *may* not have Wireless drivers.
  
[[/resources/VM settings.jpg]]
  
6)	You should now be presented with the ‘Advanced Menu’ as your TurnKey LAMP should now be installed & configured – so reboot the appliance & we’ll begin working with it.

7)	On the First Running Screen, it should present you with the IP addresses & ports to access different components – take note of these.  We will mainly be utilizing the Web, Web Shell & SSH/SFTP in our usage of TurnKey.

[[/resources/VM TurnKey.jpg]]
  
8)	Now open a Web Browser on your Host OS, and type in the IP Address given for ‘Web’ (see image above) and you should be presented with a landing page for the TurnKey LAMP appliance you’ve setup.  Click on the “Web Shell” icon.
  
[[/resources/Browser TurnKey Lamp.jpg]]
  
9)	As the TurnKey Appliance uses ‘Self Signed’ certificates, your web browser will report the LAMP Appliance as being an ‘Unsafe Site’ (see image below).  Ignore these warnings, and continue to access the site.
  
[[resources/Not Private.jpg]]
   
[[resources/Bash login.jpg]]
   
10)	Now we’ll log into LAMP – the Username is “root”, while the password will be what you entered during the initial install.   Once you’ve logged into LAMP, you’ll be using Bash, and we can now enter commands to complete the install/configuration of our appliance.
   
11)	Firstly we’ll install Security Updates.  So at the cursor type `turnkey-install-security-updates` – this may take several minutes to complete.
At this stage, our TurnKey Appliance is actually just a Virtual Machine, with a minimal install of Debian Linux, Appache, MySQL and PHP all installed.  But it lacks additional frameworks for PHP – like PHPUnit & PHPMyAdmin.  Additionally, as this is a ‘minimal’ Debian install, it lacks Sudo and other tools commonly found in Linux distro’s.
   
12)	We now want to install Sudo for Debian, to assist with installing additional packages & frameworks.  At the cursor type:   
`apt-get install sudo` and hit enter.
   
13)	We should now be ready to install the PHPUnit Framework.  At the Bash cursor, type:   
`wget https://phar.phpunit.de/phpunit.phar` then hit enter     
`chmod +x phpunit.phar` then hit enter   
`sudo mv phpunit.phar /usr/local/bin/phpunit` then hit enter   
   
14)	Now go back to your Virtualization Software and access the TurnKey Configuration Console.
Click on ‘Advanced Menu’ on the bottom, then select Reboot.   
   
[[resources/VM Console.jpg]]
   
15)	Once the Virtual Appliance has rebooted, go back to the Web browser on your Host OS, and reload the web page for the Virtual Appliance, and you should be presented with the login screen in Bash.  Once again, login as Root.
At the cursor type:    
`phpunit --version` and hit enter   
Then type `php -v` and hit enter.   
If everything worked correctly, you should now have been informed of the PHPUnit version installed & the PHP version installed (as re image below).   
   
[[resources/PHP version.jpg]]   
   
16)	We’ll now install PHPMyAdmin to make access to MySQL easier to handle;  At the Bash cursor type:   
`sudo apt-get install phpmyadmin` and hit enter.   
* Select Apache2 for the server   
* Choose YES when asked about whether to Configure the database for phpmyadmin with dbconfig-common   
* Enter your MySQL password when prompted   
* Enter the password that you want to use to log into phpmyadmin   
      
17)	After the installation is completed, we will need to add PHPMyAdmin to the Apache configuration.   At the Bash cursor type:   `sudo nano /etc/apache2/apache2.conf`.   
   
[[resources/Sudo Nano.jpg]]   
   
18)	Now you will have the Apache configuration file open, search thru till you find the listings for _Includes_, and type:   
`Include /etc/phpmyadmin/apache.conf` then press Ctrl-X, to save and quit nano.   

19)	Now restart the Apache service.  At the Bash Cursor type `sudo service apache2 restart` and hit enter.
   
20)	To access PHPMyAdmin, with your web browser, just go to the IP Address of your LAMP Stack followed by phpmyadmin;    `http://192.168.x.x/phpmyadmin`   
  - [ ] Username = root     
  - [ ] Password = ……………… _(the password you entered)_       
   
[[resources/PHPMyAdmin.jpg]]

