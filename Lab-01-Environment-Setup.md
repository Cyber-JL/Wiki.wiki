# General Information

In this lab, the task was to ti set up a small enterprise network using the VMWare Workstation environment. The goals of this lab were to:
* Become familiar with the lab environment
* Configure a firewall that separates my own local area network from other students in the call
* Configure a Windows 10 Workstation to communicate with the internet.

# Firewall - fw01
## [Firewall Configuration](https://github.com/jude-lindale/Wiki/wiki/Firewall-VM-Configuration)
Using VSphere the firewall network adapters needed to be changed. Network adapter 1 was left alone using SYS255-03-WAN and Network adapter 2 had to be changed to SYS255-03-LAN-jude.lindale.

## Assign Interface 
* In the configuration console select 1 to assign the interfaces
* WAN network adapter was named em0 
* LAN network adapter was set to em1

## Set Interface IP Adress
* In the configuration console select 2 to set interface IP Adress
  * Select 1 to set the WAN interface
  * Do not use DHCP for WAN IPv4 address
  * Set IP address to assigned IP address (in this case 10.0.17.109)
  * Set subnet mask to be 24 bit = 255.255.255.0
  * Set the WAN upstream gateway to 10.0.17.2
  * Do not use IPv6 when asked about DHCP
  * Press [ENTER] to bypass IPv6 configuration 
  * Press [n] when asked about HTTP for GUI
* Select 2 again to set the other interface IP Adress
  * Select 2 for the LAN interface
  * Do not use DHCP for LAN IPv4 address
  * The LAN IP Address is 10.0.5.2
  * Set subnet mask to 24 bit = 255.255.255.0
  * Do not enter LAN upstream gateway, press [ENTER] 
  * Do not use DHCP
  * Press [ENTER] to bypass IPv6 configuration 
  * Do not enable LAN DHCP Server
  * Do not revert to HTTP

# Windows 10 - wks01
## Windows 10 VM Configuration
* Set Network adapter 1 to LAN ie. SYS255-03-jude.lindale
* Open File Explorer
  * Right-click on “This PC”
  * Click “Properties”
  * Click on “Change Settings”
  * Click “Change” next to “To rename this computer…”
  * Then type: wks01-yourfirstname id. wsk01-jude
  * Check “firstname” to your real first name
* Set up a new local administrator account
  * Search for _lusrmgr.msc_ in search bar
  * Choose user folder
  * add new user
  * User name jude.lindale-loc
  * Full name jude.lindale-loc
  * set passowrd
  * check off password never expires
  * left click on the newly created user and choose properties
  * Choose Member of tab
  * Select groups for object type
  * Set WKS01-Jude for From this location
  * Set WKS01-Jude\Administrators for Enter the object names
  * logout and login again





