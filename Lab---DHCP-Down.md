### Objective
The objective of this lab was to configure DHCP on fs01

[[DHCP Setup]]

### Working Notes
This lab was to get DHCP up and running again. This installed adding the DHCP Server role and DHCP Server Tools for fs01. From there the DHCP scope had to be configured for fs01 which had the address pool of 10.0.5.100 to 10.0.5.175, no exclusions, no specific lease time, the router of 10.0.5.2, the DNS server of 10.0.5.6, and then to activate the scope. Once done, go to wsk03 and change the network adapter to DHCP. Then go to powershell and Release and Renew the ipconfig. Then go to ad02 and make sure that WKS02 is in the DHCP Address Leases on.