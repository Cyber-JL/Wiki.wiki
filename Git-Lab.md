# Lab 03
## Git/GitHub
The lab manual is old, because GitHub already removed the authentication method that was showed in the lab's screenshots. They introduced to new methods for pushing and pulling stuff through the command line. The first one is through a personal access token and the second one is through a SSH key based authentication. You can generate a personal key from your account setting, but I decided to go with the SSH key authentication just because all I need to do is to put my SSH public key in GitHub. Follow the steps below to successfully use SSH deploy keys based authentication.

First generate a public key using the following command:

`$ ssh-keygen -t ed25519 -C "USERNAME@EMAIL.com"`
Copy the public key:

`$ cat ~/.ssh/id_ed25519.pub`

`ex: ssh-ed25519 AAAAC3Nza..DWeRErgkAmabhQj2yj/onxlIQgli USERNAME@EMAIL.com`

Go to repository setting and open the deploy keys tab and add a deploy key. Here is an example from my repo:

![](https://lh3.googleusercontent.com/rb4I2AyXOMWRa-4htk48KEcXfjMvUcEYpv7bqLFE33x2YU7aVuQ4AuIXXBJIw_26VSO67ssqTHp2Gnv5isqi9pWFKiW2EoyzsggFWbUF3Fk7K8ENCk4vJUeLUsG-o7nVdBNRwcyDTKRFvU4DgSgcLG1uYXZlJ1WhXBbJNqYr_Tu4l_wphwyvYBRToJpHQ0XiJ9RFHy54W5_7SDMMr5n1m_V9FaXTE9RE4_-bWC-LEoBhPOho997fft6hqGiLNAgO0kvBwI0Nz1wdKdSTrO9yVYUi9ZROh3PBTbOWhmbGYOl6i_rcE5llejlcgFFyy3iE4Zi7jAp_GwPK4h_Yknhem1RauHs9aryv_cpLu-svcJyt0wBJEy4ClrB7v_FAec70NQP2AlVfNSxYMB9wnPJXLtblBcI6aW7WllNsGRmqptqYXnyrtGswfdP_wNQKi1sVU4OiTUQupf3mAqxzGE1X-0P7kTjXlsl7aAKI87JntC-Db2dlOKVEAAwQP8fB9vmzCl5-jdCcJgLYs3M-71DXm_nnOxMd0a0RPTgxPW4l0rUQ05Gp-5RyFzjG9jzF3WNhSWIQUH0Y5W1tEC2YhijQYTcMou_-a3EIzpWmNaMDygPukVcYy_q-47qHMdEHvZvt_y2K9JNzgeWzn_0fqd8nhrwDmfCyE2sxRkvq0o4Kra-ZKnsAWeMju4axOKmAH-I4V8oHUX3Klfk01hy05Op4W_HPZLnEUFIxoqbuaibkYu-N2wfozhiwKaxBEnlXwGci6yds3KDcECb3GkqAN5e4eRhECR2rkc9ZITP36wqUmvogffPkupbtaOlcLnuYzQDMJbEacGCp1R03suJGwQVGbmxHryECAkuoITm0MzOdFjRSY0zF2TeD4Veb3AWHJdJSDJUSEGiZIDOWbI-_moPrYD5wGkfEntJkFA6cmQwy=w823-h454-no?authuser=0)

## Using Git
Use the `git` command like this (for cloning, pushing, pulling, etc..):

    $ git clone git@github.com:<username>/<repository>
    $ git add .
    $ git commit -m "<commit message>"
    $ git push
    $ git status
    $ git pull

## SSH Setup
You can find below my script for configuring SSH keys, and password less login:

    # secure-ssh.sh
    # author Jude
    # You have to run the script from where the script is located at


    # Creating user
    echo Create user name?
    read USERNAME
    sudo useradd -m -d /home/$USERNAME -s /bin/bash $USERNAME
    sudo mkdir /home/$USERNAME/.sh

    # copying SSH keys
    touch /home/$USERNAME/.ssh/authorized_keys
    cat ../public-keys/id_rsa.pub >> /home/$USERNAME/.ssh/authorized_keys

    # Configuring access settings
    chmod 700 /home/$USERNAME/.ssh
    chmod 600 /home/$USERNAME/.ssh/authorized_keys
    chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
    chown -R $USERNAME:$USERNAME /home/$USERNAME

    # Disable Root SSH
    # Note this will work for both CentOS and Ubuntu

    sed -i 's/#PermitRootLogin/PermitRootLogin/g' /etc/ssh/sshd_config
    sed -i '/PermitRootLogin/s/yes/no/g' /etc/ssh/sshd_config
    systemctl restart ssh