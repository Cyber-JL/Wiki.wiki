# Summary
In this lab, I was task with running some Network commands in cmd. The commands used provided specific information about my network connectivity in general and to specific destinations.
***
## Useful Commands/Instructions
1. _ipconfig_
2. _ipconfig/all_
3. _ping_
4. _tracert_: This command will report each router encountered between your workstation and whatever connection that is being made
5. **_nslookup_**: This command line tool is used to querying the Domain Name System (DNS) to obtain domain name or IP address mapping or for any other specific DNS record. This should leave you with a prompt of “>”.

***
## Problems during lab and steps taken to fix

***
## Items(photos)/submitions
#### Part 1 

**_ipconfig_**
1. IPv4 Address: 184.171.157.49

2. Subnet Mask: 255.255.255.0

3. Default Gateway: 184.171.157.250

![Capture](https://user-images.githubusercontent.com/70959569/106186991-06e90580-6173-11eb-9574-f36c011a07a4.PNG)

**_ipconfig/all_**

1. Physical Address: E0-D4-E8-84-86-5E

2. DNS Servers:  216.93.145.253
                 216.93.145.247
![ipconfigall](https://user-images.githubusercontent.com/70959569/106187865-34827e80-6174-11eb-8752-1fc7059bf22d.PNG)

**_Ping_**

![ping](https://user-images.githubusercontent.com/70959569/106188539-1701e480-6175-11eb-8566-e6faece3d62e.PNG)

![PingGoogle](https://user-images.githubusercontent.com/70959569/106188541-179a7b00-6175-11eb-8488-946f0f59e156.PNG)

### Part 2

**_tracert www.google.com_**
Total Number of Hops: 9
![Tracert](https://user-images.githubusercontent.com/70959569/106189081-cfc82380-6175-11eb-9e96-289670765776.PNG)

**_nslookup**
Actual name of www.youtube.com: youtube-ui.l.google.com

Number of IP addresses assigned to www.youtube.com: 19
![nslookupyoutube](https://user-images.githubusercontent.com/70959569/106189754-b2e02000-6176-11eb-9e28-de326677871b.PNG)

Actual name for www.champlain.edu: ns.champlain.edu
                                   www.champlain.edu

Number of IP addresses assigned to www.champlain.edu: 2
![nslookupchamplain](https://user-images.githubusercontent.com/70959569/106190201-50d3ea80-6177-11eb-9468-d0787b5fe63f.PNG)

## Tech Journal Lab Questions
Record the following for the commands:

**ipconfig**

This command provides all current TCP/IP network configuration value, refreshes Dynamic Host Configuration Protocol (DHCP), and Domain Name System (DSN). When used without any parameters the command displays IPv4 and IPv6 addresses, subnet mask, and default gateway for all adapters.

We can use this command to have fast access to view IPv4 and IPv6 addresses, subnet mask, and default gateway for all adapters in addition to the TCP/IP network configuration value, DHCP, DSN

**ping**

The command provides verification for IP connectivity to other TCP/IP by sending Internet Control Message Protocol (ICMP) echo Request messages and displays the receipt of corresponding echo Reply messages alongside the amount of time it took to send the request and receive the receipt.

This command can be used to troubleshoot connectivity, reachability, and name resolution. It can also be used to test both the computer name and the IP address of the computer.



**tracert**

The command provides the path by sending the first echo Request message with a TTL of 1 and incrementing the TTL by 1 on each subsequent transmission until the target responds or the maximum number of hops is reached.

This command can be used to figure out how many hops are taken to get to the desired destination.


**nslookup **

The command provides information about the impute Domain Name System (DNS) and the number of IP addresses that are assigned to any given link.

It can be used to find the true name of DNS of a link and the number of IP addresses that are assigned to said link



Document how you open a command prompt on Windows.

1. Click on the magnifying glass on the bottom left of the toolbar

2. In the search bar type CMD and press enter or click on the Command Prompt application when you see it


