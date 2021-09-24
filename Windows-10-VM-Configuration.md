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

* CMD
  * Open Command Prompt or CMD
  * Use the [`whoami`](https://github.com/jude-lindale/Wiki/wiki/Command-Dictinary) command

* Internet Protocal Version 4 (TCP/IPv4) Propterties
  * Open settings and choose network and internet
  * Click on change adapter options
  * Right click the adapter and choose properties
  * Look for the check box that says 'Internet Protocal Version 4 (TCP/IPv4) and click on it
  * Click the properties tab, if not already done:
    * Put the IP address as 10.0.5.100
    * Put the Subnet mask as 255.255.255.0
    * Put the Default gateway and Preferred DNS server as 10.0.5.1 then press ok

### Next is [[FW01 GUI Configuration]]
