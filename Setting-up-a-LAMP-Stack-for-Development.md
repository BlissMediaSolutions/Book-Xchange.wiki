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


