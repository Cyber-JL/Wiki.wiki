# Containerization with Docker
- Set network adapter to sys265 LAN
- `sudo vi /etc/netplan/00-installer-config.yaml`

       network:
          ethernet:
             ens160:
               addresses:
                   - <ip adress of machine>
               gateway4: <ip address of dateway>
               nameservers:
                  addresses: <[addresse(s) of nameserver(s)/dns>
          version 2

![](https://lh3.googleusercontent.com/bc2F18W-ufW5ubIhB437ROVISJcq0ifZbENrUUrvdvbY1FFSexmnRuDdyOMGq7wlTmlR77AV6ZJAr8-_EOtcrjDeme6WOQMe3HZiqEaY8eo8AuNktnsemoMLvPh_tuw5v5Q3a3TnEdPoP13wDotJrRL1_CMJwiKbVncfupC_ZubVqcwkrWnd5gyVEjWFYtqf-o1D2pqPJfOTwBczpJmo0axtGB7OALsXNw2JQPedfSFvp4NnF52PVT4COeea_RyWJVWTkWN3tYKqWFv7QWxAy5yRwx5JJ_melXWYEf63Y2qSogcmQ7vYNp8ENP8udnsTrDx6vnUF1u-0MU0bu20kLsfIXIkv2G1NXhmvt1_YkR96fF3FISkgqek2KpRDDummJLL9qIYsODK6B4j4a9mbWuOZcXYo4ox_ADReROjZOsmKwXGt97yVfCy2VmnNGn9p4bUeh_Ni2SNg3mvqrSwpM-YOpXz8QSAQSdf7mIa_eh6yv0p8j7BMTnHNjYhgiV_rbuOGIVDrx5fLwDmzQ52sG7X0_IFN1jLZ4YyTXgKaiPSwk_1fdxtnNkdv1ObRELMepkG4k7DSlvn01GQg8_q2ndJV6IIEee_H4O1-Ahk9gEa0SvqNYsFu3mEOF06w39Q2zHrzyij-lHsLoz2I0_ZnJTM0w5z6OZVMI6wHK5MvchuLuffnCxhx2nuEZ7TqxoRJtDP9n_wZAC7X18HXsuYv8P5r_qujSzHHjtv5LPiwcBuHcq--mrdQz1UVcNXPCQ=w832-h336-no?authuser=0)

- add a user `sudo adduser jude`
- It prompts for all information give it a password
- `sudo usermod -aG sudo jude`
- `vi /etc/hostname`
- update cloud.cfg
- set-hostname docker01-jude
- Make sure to reboot the system
- Go add a A and PTR dns record.
- Disable remote root ssh
    -  `vi /etc/ssh/sshd_config`
    - `systemctl restart sshd` 

# Install and Use Docker on Ubuntu 20.04

- `sudo apt update`
- `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
-` curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
- `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
- `sudo apt update`
- `apt-cache policy docker-ce`
- `sudo apt install docker-ce`
- `sudo systemctl status docker`

# Executing Docker command without sudo
- `sudo usermod -aG docker ${USER}`
- `su - ${USER}`
- `id -nG`
- `sudo usermod -aG docker username`

# Using the Docker command
- type docker and then double hit tab and then you see everything
- Ex. `docker run hello-world`

# Install and use Docker Compose
- `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
- `sudo chmod +x /usr/local/bin/docker-compose`
- `docker-compose --version`
-` docker run --rm archlinux:latest /bin/echo "hello sys265"`
- `docker images`

# Docker Arch Linux Container
- `cat /etc/lsb-release`
- `echo "Current Kernel is:$(uname -a)"`
- `docker run -it archlinux /bin/unasme -a `
- `docker run -d -P training/webapp python app.py`
-` docker ps`

# Docker Networking
- Add 32768 to the firewall 
- Then go to docker01-jude:49153 
- `docker ps` 
- `docker stop nervous higle`
- `docker ps`

# Compose and WordPress
- mkdir wordpress
- cd into wordpress 
- create file docker-compose.yml

![](https://lh3.googleusercontent.com/xQgBEiYGNVQBYAV7ojYotWC5MJOCyzepmRMmn7D1XVeH6sQSLBPHiqieKX_9f3h3g4W9AHh_P6DL03DndvPVMLl1NzEmdAVJAdDCM8gSiWIdPdHpSrYtGN_9K9KhiHJY1Q00LxE_4gRj796JGCRHWLBSobF_u1LSIlHipHqYQHakWRpujXo06A9tWH85c4TlUCaLqI5n8dWFzK4uwe5TtcwnQf0PcSuCHy5WO-wH3kDuldr0k9s08cyDuJjxgborO0puIRTS4D3PgSwD9x7jC-vKjaDK7NgP2IpICac4xLvDXVfoGDrocnwBYTh0tYl4GDEt5K41KDm4IrU2j3v9yT20wm19u_C26Oo-Plk4ynWZO3zXSqrn2puXi6oP_M4z8wAyp4Jrpw5Iz8a-ngeh4q_1lvaU6PhKKBSPjVYl8WCAv8llBqsWdW5UmCEZiVc-AThVOTjr2ephlrPWENIk-z_8Mawt-XUkrI3_Yv1G9F284rkt7IuxVQm8qCJmqiY0htbHhzVMf4JU_pxgu2ZYhQsHJTkmoZJyupgKDUP8zzIhmK36h7NakTdH4ZnhXad0lACPF-QRg6hNRVSQnYcmkDGNmG4abbq7NO1z46V4x3ygqhbCwd4QetF8SmVvFe8mqRJ1U5F_w5h9jB9gstsdHxg3cMf7Z3HBaw0nja55vhaTIH3BG5TS7eWuFF7-ZjTbXmkdemQj4YJFy43hctZ4TwivCoGctGWsNXlpKADhnOyT04rc4rflHHoGBgb0fUV1dBZTRL0PC67vs0cdjq4SGF2IauqG36whuhKMnypFPzZOniPWn_vih81PJAMXisiYX3UBvH0tRiO3ap8qKUVPoQwSsUJ3LAP1527sRrgii31VOq2jjNbxp4wdIQdvk3V5bIUfh2XYpqMEtosrUqNGsVKoNnhltR22wyO8A4xv=w929-h792-no?authuser=0)

- When all set run `docker-compose up -d`
- Go to the browser and type in your docker01-jude:80
- And complete the setup

# Basic Docker commands
- `docker ps`
    - basically you can see the services run and what port
- docker stop, start, rm, pause, they are all basic commands and basically do with how you say.
- `docker-compose up -d`, The -d shorthand stands for - -detach which is used to run a container in background and print container ID. the -P shorthand stands for - - publish-all which means publish all exposed ports to random ports