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

[[/resources/VM turnKey.jpg]]
  
8)	Now open a Web Browser on your Host OS, and type in the IP Address given for ‘Web’ (see image above) and you should be presented with a landing page for the TurnKey LAMP appliance you’ve setup.  Click on the “Web Shell” icon.
  
[[/resources/Browser TurnkKey Lamp.jpg]]
  
9)	As the TurnKey Appliance uses ‘Self Signed’ certificates, your web browser will report the LAMP Appliance as being an ‘Unsafe Site’ (see image below).  Ignore these warnings, and continue to access the site.
