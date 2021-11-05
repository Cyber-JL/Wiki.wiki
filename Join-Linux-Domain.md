1. As root install realmd using the command `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
2. Once installed enable realmd using systemctl and start realmd using systemctl
3. Once started run the command `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
    - where your-domain-admin-username@yourdomain.local is jude-adm@jude.local
    -  and yourdomain.local is jude.local
4. if done correctly you will be asked to put in a password and web01-jude will show up in  the computer section of Active Directory Users and Computers on ad02