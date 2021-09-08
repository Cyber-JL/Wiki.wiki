# General Information

In this lab, the task was to ti set up a small enterprise network using the VMWare Workstation environment. The goals of this lab were to:
* Become familiar with the lab environment
* Configure a firewall that separates my own local area network from other students in the call
* Configure a Windows 10 Workstation to communicate with the internet.

# Firewall - fw01
## [Firewall Configuration](https://github.com/jude-lindale/Wiki/wiki/Firewall-VM-Configuration)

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





