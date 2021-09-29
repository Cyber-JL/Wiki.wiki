# Configuring DHCP Services
1. Run the `sudo -i` command, 
2. open the dhcp configuration
* `vi /etc/dhcp/dhcpd.conf`
3. Typing very carefully, enter the following that is in `` into your new file below the comments: 
* Line 1: `subnet 10.0.5.0 netmask 255.255.255.0 {`
* Line 2: press [tab] and enter `option routers 10.0.5.2;`
* Line 3: press [tab] and enter `option subnet-mask 255.255.255.0;`
* Line 4: press [tab] and enter `option domain-name "jude.local";`
* Line 5: press [tab] and enter `domain-name-servers 10.0.5.5;`
* Line 6: press [tab] and enter `range 10.0.5.100 10.0.5.150;`
* Line 7: `}`

