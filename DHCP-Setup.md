1. The first thing to do is to make sure that the server role of DHCP Server and the Feature DHCP Server Tools is downloaded for fs01
2. The Server Role is in the list of Roles while the Feature is under Remote Server Administration Tools then Role Administration Tools and that is where to find DHCP Server Tools
3. Once that is done go to DHCP on the sidebar or the tool dropdown
4. Select DHCP
5. From there create the Scope
6. Choose the fs01 server 
7. Then IPv4
8. Right-click and choose New Scope
    *  Adress pool 10.0.5.150 to 10.0.5.175
    * click next no exclusions
    *  next on lease time
    * yes configure DHCP options
    * For router put default gateway 10.0.5.2
    * add DNS server i.e. ad02-jude
    * nothing for WIMS sever
    * Activate Scope
9. Go to wsk03-jude
10. Make sure network adapter is DHCP not static
11. Go to PowerShell
12. Release and Renew ipconfig
13. Make sure that WSK03 is in the the DHCP Address Leases on ad02
   