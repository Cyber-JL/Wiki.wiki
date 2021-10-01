# FW01 GUI Configuration

* Open Explorer and put the default gateway in the search bar (10.0.5.2)
* When prompted sign in to pfsense
* Use the setup wizard
 * System Wizard: General Information 
   * Hostname: fw1-jude
   * Domain: jude.local
   * Primary DNS: 8.8.8.8 (Google)
 * System Wizard: Configure WAN Interface
   * Set  IP Address to  10.0.17.109
   * Set Subnet mask to 24
   * Set Upstream gateway to 10.0.5.2
   * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

[[Lab 02 DNS + ADDS Role]]
