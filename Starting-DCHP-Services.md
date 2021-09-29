# Starting DHCP Services and Enabling the service to start at boot
1. Make sure to be in root
2. Enter the following:
        
        systemctl add dhcpd.service
        systemctl daemon-reload
        systemctl enable dhcpd
        systemctl start dhcpd
        systemctl status dhcpd

### Next is [[Configuring the Firewall to allow incoming DHCP requests]]
