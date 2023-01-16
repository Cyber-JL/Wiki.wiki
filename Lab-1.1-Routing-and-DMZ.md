## Basic Configuring 
### rw01
1. First is to make sure that rw01 is set to the right network adapter in this case it should be SEC350-WAN
2. Next is to login to rw01 as champuser and change its default password using the following command:
    
       sudo passwd champuser

3. Then add a new sudo user using the command below:

       sudo useradd jude
       sudo passwd jude
       sudo usermod -aG sudo jude
4. Next is to change the hostname of the machine which can be done using the command:

        sudo hostnamectl set-hostname rw01-jude

5. The last step is to make sure the the machine has its assigned static ip which can be down via the gui or `nmtui` it should look similar to the following: 

![2023-01-16 14_24_20-VMware Horizon](https://user-images.githubusercontent.com/70959569/212752822-960785b7-4bfa-445a-a183-be57bec2b07d.png)

6. reboot so that the hostname can take effect 

[[fw01 (vyOS)]]

### web01
1. First is to make sure that web01 is set to the right network adapter in this case it should be SEC350-01-DMZ-jude.lindale
2. like the other machines web01 will need it IP address and hostname changed which can be done via `nmtui`, as well as a new sudo user and to change the passwords for champuser and root:

![2023-01-16 14_44_26-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755334-69260b2f-ae45-46a3-b429-8ac5f8682001.png)

![2023-01-16 14_44_50-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755368-35738d4e-8ea7-41d4-9b99-5e63582b8bf7.png)

### Configuring httpd on web01 & Configuring firewall on web01
1. First is to install httpd using the following command:

       sudo yum install httpd -y

2. Once installed enable and start httpd:

        sudo systemctl enable httpd
        sudo systemctl start httpd

3. Then allow port 80/tcp and 443/tcp or services http and https throught the firewall or just do all for good measure:

       firewall-cmd --permanent --add-port 80/tcp
       firewall-cmd --permanent --add-port 445/tcp
       firewall-cmd --permanent --add-service http
       firewall-cmd --permanent --add-service https
       firewall-cmd --reload



### log01
1. First is to make sure that web01 is set to the right network adapter in this case it should be SEC350-01-DMZ-jude.lindale
2. like the other machines web01 will need it IP address and hostname changed which can be done via `nmtui`, as well as a new sudo user and to change the passwords for root:

![2023-01-16 14_47_40-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755748-70f0c802-5666-49c9-a877-36b0b24d0405.png)

![2023-01-16 14_48_01-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755755-723ac4e2-71ce-4a30-8e81-f7f3666874d4.png)


## Testing httpd on web01 from rw01
1. on rw01 go to the network connects panel and add a route: 

![2023-01-16 15_02_23-VMware Horizon](https://user-images.githubusercontent.com/70959569/212757692-c12a3319-9433-4213-9279-87e5b702c994.png)

## Configuring rsyslog 
### log01
1. Install rsyslog by running the following command:

       sudo yum install rsyslog -y

2. Allow port 514/UDP and 514/TCP throught the firewall: 

       firewall-cmd --permanent --add-port 514/tcp
       firewall-cmd --permanent --add-port 514/tcp
       firewall-cmd --reload

3. Then edit rsyslog.conf to receive syslog messages via the specifed ports:

        vi /etc/rsyslog.conf

![2023-01-16 15_06_39-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758176-c723a5c0-7aae-438b-9977-b8511402ac51.png)

4. Then check if rsyslog is listening:

       netstat -tupan | grep 514

![2023-01-16 15_08_03-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758329-906ff216-d1df-46b7-8e51-d820c564f0ad.png)

### web01
1. On web01 install rsyslog:

       sudo yum install rsyslog -y

2. Then create the following file: /etc/rsyslog.d/sec350.conf:

       vi /etc/rsyslog.d/sec350.conf

![2023-01-16 15_10_37-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758627-5fcc1ae9-aa83-4c47-9a6e-cc5c65df9334.png)


       NOTE:
       the line in sec350.conf means:
       user=syslog facility
       notice=syslog priority
       @=UDP, @@ means TCP, so we are only going to send UDP
       172.16.50.5=Remote Syslog Server


### Test rsyslog messaging from web01 to log01
1. on log01 run the following command:

       tail -f /var/log/messages

2. From web01, after restarting rsyslog, run the command:

        logger -t test TESTFROMWEB01TOLOG01

### rw01->SSH->web01->SSH->log01
1. lastly on rw01 in a terminal ssh to web01

        ssh jude@172.16.60.3

2. one sshed into web01 ssh into log01 from there

        ssh jude@172.16.60.5    



