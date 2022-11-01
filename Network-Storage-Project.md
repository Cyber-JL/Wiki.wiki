# Enviroment Minimun requirements
- 4 Centos 7 minimum
   - 1 Master server (moose1)
   - 1 Meta Server(moose2)
   - 2 Chunk servers with 2HDDs or 2 Partitions (moose3 & moose4)
- A working DNS

# Installing MooseFS:
As Root:
- Add the appropriate key to package manager:

      curl "http://ppa.moosefs.com/RPM-GPG-KEY- MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS 

- Add the repository entry to yum repo:

      curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

# MooseFS Master Server(s) installation: 
As Root:
- Install package moosefs-master by running the following command:

      yum install moosefs-master  moosefs-cgi moosefs-cgiserv moosefs-cli

- Sample configuration files will be created in /etc/mfs with the extension *.sample (MooseFS 3.0+) or *.dist (MooseFS 2.0). Use these files as your target configuration files: 

      cd /etc/mfs 
      cp mfsmaster.cfg.sample mfsmaster.cfg 
      cp mfsexports.cfg.sample mfsexports.cfg

- File mfsexports.cfg specifies which users’ computers can mount the file system and with what privileges. For example, to specify that only machines addressed as 192.168.2.x can use the whole structure of MooseFS resources (/) in read/write mode, in the first line which is not commented out change the asterisk (*) to 192.168.2.0/24, so that you’ll have: 

      10.0.5.0/24 / rw , alldirs , maproot =0
 
- Start MooseFS Master Server using this command: 

      systemctl enable moosefs - master
      systemctl start moosefs - master

- Run MooseFS CGI Monitor with systemd: 

      systemctl enable moosefs-cgiserv
      systemctl start moosefs-cgiserv
 
# Chunk servers installation:
 
