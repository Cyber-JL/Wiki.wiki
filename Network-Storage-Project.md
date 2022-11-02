# Enviroment Minimun requirements
- 4 Centos 7 minimum
   - 1 Master server (moose1)
     - moose1 IP: 10.0.5.200/24
   - 1 Meta Server(moose2)
     - moose2 IP: 10.0.5.16/24
   - 2 Chunk servers with 2HDDs or 2 Partitions (moose3 & moose4)
      - moose3 IP: 10.0.5.17/24
      - moose4 IP: 10.0.5.18/24
- A working DNS

# Installing MooseFS:
As Root on all machines:
- Add the appropriate key to package manager:

      curl "http://ppa.moosefs.com/RPM-GPG-KEY- MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS 

- Add the repository entry to yum repo:

      curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

# MooseFS Master Server(s) installation: 
As Root:
- Install package moosefs-master by running the following command:

      yum install moosefs-master  moosefs-cgi moosefs-cgiserv moosefs-cli

- Sample configuration files will be created in /etc/mfs with the extension *.sample (MooseFS 3.0+). We will use these files as the target configuration files: 

      cd /etc/mfs 
      cp mfsmaster.cfg.sample mfsmaster.cfg 
      cp mfsexports.cfg.sample mfsexports.cfg

- File mfsexports.cfg specifies which users’ computers can mount the file system and with what privileges. For example, to specify that only machines addressed as 192.168.2.x can use the whole structure of MooseFS resources (/) in read/write mode, in the first line which is not commented out change the asterisk (*) to 192.168.2.0/24, so that you’ll have: 
      
      vi /etc/mfs/mfsexports.cfg ### if you are not in the directory
      vi mfsexports.cfg ### if you are in the direcory

      10.0.5.0/24 / rw , alldirs , maproot =0 ### find this line and change the ip to how it is shown

We will leave mfsmaster.cfg as is.
 
- Start MooseFS Master Server using this command: 

      systemctl enable moosefs - master
      systemctl start moosefs - master

- Run MooseFS CGI Monitor with systemd: 

      systemctl enable moosefs-cgiserv
      systemctl start moosefs-cgiserv

- Edit firewall: 

      firewall-cmd --zone=public --add-service=http --permanent
      firewall-cmd --zone=public --add-port=9425/tcp --permanent
      firewall-cmd --zone=public --add-port=9419/tcp --permanent
      firewall-cmd --zone=public --add-port=9420/tcp --permanent
      firewall-cmd --zone=public --add-port=9421/tcp --permanent

# Metalogger backup server installation:
- install metaloger:

      yum install moosefs-metalogger

- Edit MooseFS Metalogger to point to DNS name of Master Server:

      cd /etc/mfs
      vi mfsmetalogger.cfg ### change name of desired master to DNS name  
 
- Start MooseFS Metalogger as a service:

      systemctl enable moosefs-metalogger
      systemctl start moosefs-metalogger

# Chunk servers installation:
- install chunkserver:

      yum install moosefs-chunkserver

- prepare basic configuration files for the mfschunkserver:

      cd /etc/mfs
      cp mfschunkserver.cfg.sample mfschunkserver.cfg
      cp mfshdd.cfg.sample mfshdd.cfg

- edit mfschunkserver.cfg to connect with master server:

     MASTER_HOST = 10.0.5.200

- edit mfshdd.cfg:

      /mnt/mfschunks1 

- Create/Format Partition:

    mkdir /mnt/mfschunks1
    chown -R mfs:mfs /mnt/mfschunks1

- Start chunk servers:

    systemctl enable moosefs-chunkserver
    systemctl start moosefs-chunkserver





