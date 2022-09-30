# CA & Server Setup

## Both
- check that the network adapter is set to bridged
- power on both machines and run through basic setup
- Run `nmtui` and under network press space over 'automatically connect
- run `systemctl restart network' 
- As root
- run `useradd jude` which created a profile, 
- Then `passwd jude [password]` which put a password for the user
- Then `usermod -aG wheel jude` which added the user to the wheel group.
- test the network by `ping -c 1 google.com`
- allow http through firewall `firewall-cmd --permanent --add-port=80/tcp`
- allow ssh through firewall `firewall-cmd --permanent --add-port=22(either /tcp, /ssh, /scp)`
- Reload firewall config: `firewall-cmd --reload`
- Verify that firewall is open: `firewall-cmd --query-port=80/tcp`
- install sshd `yuminstall -y sshd`
- Enable httpd: `systemctl enable sshd`
- Start the httpd service: `systemctl start sshd`
- Let's check the current Apache status: `systemctl status sshd`

## Server
- install Apache/httpd `yum install -y httpd `
- Enable httpd: `systemctl enable httpd`
- Start the httpd service: `systemctl start httpd`
- Let's check the current Apache status: `systemctl status httpd`
- check web server by running `curl http://Your_IP_Here | grep "working properly"`


# Certs
## CA
- `cd /etc/pki/CA`
- `touch index.txt`   (CA uses to keep track of certs)
- `echo 1000 > serial`  (used to assign serial #’s to certs)
- create private key `openssl genrsa -des3 -out private/cakey.pem 2048`
- create CA Cert `openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`

## Server
- create cert request `openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr`
- send csr file to CA `scp foobar.txt your_username@remotehost.edu:/some/remote/directory`

## CA
- sign cert `openssl ca -out websrv.crt -infiles websrv.csr`
- send signed cert back `scp foobar.txt your_username@remotehost.edu:/some/remote/directory`


# HTTPS
- on web server make sure to copy the files into the following locations:
    - `Web Server certificate: /etc/pki/tls/certs`
    - `Web server private key: /etc/pki/tls/private`
- install mod-ssl for apache
    - `yum -y install mod_ssl`
- update `/etc/httpd/conf.d/ssl.conf`
    - Find SSLCertificateFile and make sure the path and filename match your certificate file
    - Find SSLCertificateKeyFile and make sure the path and filename match your key file
    - Save file
- on both machines Update firewall to allow port 443 - reload firewall
    - `firewall-cmd --permanent --add-port=443/tcp`
    - `firewall-cmd --reload`
- restart httpd
    - `systemctl restart httpd`
