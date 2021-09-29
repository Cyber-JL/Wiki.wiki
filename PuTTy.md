### Install PuTTy
1. Go to the web page hhtps://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
2. Download the version called putty-64bit.[version#]-installer.msi
### Connect to DHCP01 via PuTTy
1. Open PuTTy
2. For the PuTTy Configuration put:
* Host Name (or IP address): dhcp01-jude
* Port: 22
* Connection Type: SSH
* Saved Sessions: dhcp01-jude
* Click save and then click load
3. Once connected login to dhcp01 as the user
4. install dhcp
* `sudo yum install dhcp`

### Next is [[Configuring DHCP Services]]
