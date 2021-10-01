1. For dhcp01 change network adapter 1 to be SYS255-03-LAN-jude.lindale
2. In the linux consol run `ifconfig` to check the existing IP that is supplied by a DHCP server
3. As root run `nmtui`
4. Press enter on "edit a connection"
5. Then choose the edit option
6. Hit enter on the automatic option for IPc4 Config and change to manual
7. Hit enter on the show option
  - For the IP address put 10.0.5.3/24 
  - For the Gateway put 10.0.5.2
  - For the DNS put 10.0.5.5
  - The Search Domain yournmae.local ie. jude.local
8. Choose the ok option
9. Then choose the back option
10. When back on the Network Manager go to set system hostname
  - Change the host name to dhcp01-yourname is. dhcp01-jude

[[Lab 03 Linux Configuration]]