### Main server setup
1. In vSphere find and edit ad01's network adapter options
2. Network adapter 1 should be changed to, if not already, SYS255-02-LAN-jude.lindale
3. Use default settings with the following exceptions
   * Product Key -> Do this later
   * Administrator Password
### Host and Network Configuration
1. Find the Server Manager application
2. Start with changing the Ethernet adapter options for IPv4 by looking at the Local Server or the network icon on the bottom-right in the taskbar
3. The IPv4 option configuration should be:
   * IP Address:  10.0.5.5
   * Netmask: 255.255.255.0
   * Gateway 10.0.5.2 (Make sure fw01 is running).
   * DNS 10.0.5.2
4. If asked to make the PC discoverable select yes
5. The computer will reboot
### Check Netowrking
1. Using a command or powershell prompt run the commands:
   * [`whoami`](https://github.com/jude-lindale/Wiki/wiki/Command-Dictionary)
   * `ping`

### Next is to [Installing the ADDS Role](https://github.com/jude-lindale/Wiki/wiki/Installing-the-ADDS-Role)