# Enviroment Minimun requirements
- 4 Centos 7 minimum
   - 1 Master server (moose1)
     - moose1 IP: 10.0.5.200/24
   - 1 Meta Server(moose2)
     - moose2 IP: 10.0.5.16/24
   - 2 Chunk servers with at least 2HDD or 2 Partition
      - moose3 IP: 10.0.5.17/24
      - moose4 IP: 10.0.5.18/24
   - 2 client
      - moose3 IP: 10.0.5.17/24
      - moose4 IP: 10.0.5.18/24
- A working DNS on the master server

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

- mfsexports.cfg specifies which users’ computers can mount the file system and with what privileges. We want to edit this file.
      
      vi /etc/mfs/mfsexports.cfg ### if you are not in the directory
      vi mfsexports.cfg ### if you are in the direcory

![](https://lh3.googleusercontent.com/l0JDGYZ4Su7XosCP2szxRZ7LUAcyNNCdB-iBe9UTzCkSHzS5qvXpwps2QhyAezUfkM4ZQs3b6FqNBkhfR_aADF0XFMkJWfAEA7YB1LJwaS_gIGMshAFpJ45gIcRIZw93oL5VyDEKwRoJmpikO8j_AsxMzYIpZgqha5i6o0S4FzYC8JQ6CO_UO41iT8p9ah1cBOP5rLfr9ZwbQ56z9s_RNCBv1_xRZacJS7hT5Tz_tW5gzpNRug_t1Ih-qbaKbmxPSDDJKDxEsDzritDXXeASBNwwV5Cs0A0rdO7tBe6nWKEzb_IjmVXcHc5UvoqFgQ71ehglUEGFXS7ki9EdMddkhX3yXLX2AsGcE89YtY_ZgkU7EREtLEqg_SNklS616Iw8965GXm7QeBDXAhxIRWQyYOkpUKudN3oJtss4vovndgHIZyo77bE9De9M0dPa1MUgGtvJIixIXTYVMnh-9I_b-d_cN4HF6Wo0WqQAorR8ZSsrNfAYbOqZvjibcI7bz46dqauRFQ4ecyTbF56Ulew55OE4RZE-Aet5xAxa6zze4As6vFhl-Stj1ysO2l-7W4OwkDlhYbEHxhXtYbu4mnwlifYE3qGjXkb1M9_dIkSggfOIL58cFo_QQdLIyI1G6eoTiUC5umSSgAa-EMnsB5lRC4kMZI5vLwjAvFuv-DNAok1pt6xAQipEQmWT-ckMhMC7Xv4EtYqVp3Jv_EwlVGN-eWtNVP6qxw1ho7Xe8ftEDkqcNytphGrZRGNlxlB83gnvVi_fZTHFmPjuQBcgwaagUb5CiQBpOTmncrLyAgZCdPIfFoQDVhMUKax4pwo4Qj9QtpcK5Xx8QKR6JC5pqLRPxiRCsOwOgLBJDUiPpKR9zhUvVVs6CjPkF2GpK1QshyegkEfjp-Wn9Y0ycLLYG7oQZlbsQcNhgEnwi9ZW2YZUVK0wrs5V=w1237-h95-no?authuser=0)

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
      vi mfsmetalogger.cfg ### change name of desired master to it ip address

![](https://lh3.googleusercontent.com/4lVkzcHNK94X6bIoGb6FLt0dJURrW-8yB2D9XIX05OOyHmOaoxV61ATLSWTFA-syA2oteDtYMMCFbu8vnOAv7OGcfc6tsxC0LON2e9LTo_dSEPbbMIMYBwKKPssdNcdZpUNiZA1Q-eC242vWCfuEyeQCRZBJwG1ahfvs6a5m02w0EuwhYIKLCcfN7zHUMidEwPuCw2DWu8pQsU6pR9AYvdm_0g27NwRLRrKedXAkIL308WuQIQX4smoZlM_wLkmswm-Xvz6xpVfh-tY8pDucQGVrtp73s6H1rJ-NZlFOS4lQVlDGq1nxSglbaNS5Hc2DvVTDGJSNDUjBrHvt2YZY0FgzklnNv5LfQhZPiHurtK-BEVhaskscO0idDVGyMdkOJt6DyFnHX-8sSEok6I-aQriqtJPiJyPiLG6GoT023WfpqAHSsxfT0GAQ_USH1KxML6tJJHrwXwSg3bS2tT6O4jI9X9ULU-46j3WuYvoSK4U1wnIpMlVaxQGhVYS533_fTrFM4P5jeHokUxSMcIAgBJCdeusQ5a9eCcmeVFNTieROQsRRBKV22gqoh3mA3dolZvUnXtfycU3CzwpfGHTxpSNkri5eXGabrCXWCWCiAudyTW3zmI87Pf_T-9FfHHEMh0-qn-UJ60qHYfMEBSDd4dKJTNI9LxJHQHJkFFEeSusAo9jOz-Euju86IAZ62pPFcwACUwo7T0FR3dZOgX0oFwzUlYRUcKH41cXWUU7rRlFvJxnZiW78MSWrgxfwx0qCP2-ACbKN2oSivx6f7fX6woWlApLN1cKzM3PnQgd9mop0kFOXFcdGiPgrrgPZXoEjkesFlr1P7guA0cy5Ux7bppAOzJhLy9JyqEdaY184aA4U_cTgBVMaGct6b9IVyhLR6yWnbJ2d2S4XVD1WlyUTzMfMtsu1OsZbLgGB4QHl5v73mixr=w1237-h83-no?authuser=0)
 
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

![](https://lh3.googleusercontent.com/W0ZWM6mRUAVicGoCwBglFoL0Dcx9z2pbPdfbgb4LgquAjzygq5MchvebcB7tDREHeRdLFLLPrIfD-ABO24LCX8jvy_4R--uvnuPAc1nTcEhciEgZ23WONeTQrv_QC-x2cWS1jOX7ruq1DlRZdJdLn_zI8aujwS-l1FdS4JSWLNmpgsAtqrfAqg6kimYtqijMz1pu-qzI4FhSa39cYCJGJPwwP7YtI8NAGt5IGmW_5y7mkp-MQ4s7emgb3MrEhJqhzW7g5B88FI2RAxcJ9ieu_UzSpNwt12YPaGOG3S2E_JkCCUCLI9mSAN7mKDSSC7qOiJDpDfFa7_1y5WYeOQXPJpQKSZvNc4drGPCVy5uORYA8LrJX_vs-wZl4KRDTtzz_xPyWqz38m3kWrykob_VrckhbJlyn_wxUIZbT_Qv9UIYC4oQvGAwwJnk5pL9aL6o9gCjIoFbE2HJ3FJ_D8ic2BazwOV2r_7-ruoLMI0ATTOglnFR_9y8dtMc7EtWwf94b70RpmH9JZwpVMGvGHogOZrEg8JacOGV1euzs3qKvbI1Zg0USNTt01syQl4aajJ167og69qXQiJf5c310_FkO04VorI0iItFDcb25df00t0Fs97LrroFF_IXS6v1USW6dauReDrMDJSV4UHLr4qVxliO16cMUj36YgDriZdgP73LpOlpLrKhPE4RXZLoel9plbjNqCFgMiSYYerJTHWBbZhuPs0Qal_NsOt_NhXyZlJ6EsrtdW0l0GLdUk5C0NU66H5xaT2KlFwTia77UYJcTk35l-VmUVZcHeTCXNsuCOd_qLkO9Qzv6GLSS3Bii9b-HbsnB0Fth23o-wY4JX0SUT7zxbHBhlYuYMwtngPCYB_i2ydGmpUGb_0s_lEdTUT9GFfT-D8_aJWAjos4TbWXYF27AsXiYLDAlikExSy02ejamA5aF=w1237-h73-no?authuser=0)

- edit mfshdd.cfg:

      /mnt/mfschunks1 
      /mnt/mfschunks2

![](https://lh3.googleusercontent.com/ulNEhQi9goD8SV0qrhun5pRnlY7d8pURPPv2np4MAS7OstXU4GytC9xK2aE9r46UmpvywTvMRmL1uxZQgU2TcfBmR-7C4b2_twFOWSXds0m1I4K6-3rj5-FbHKkAAH0ItHCoEba-hsgHB22fZeKgYUc5d7HasGFk-cX1zIfQyv7v010NB0m8V2e-iRlqMAdRvLHzcYRbk8dTSx160B_EGUSOOIr-ZzGMQrsf6WNau26lIa3T9fWJ_aJe9ga8huExISVHYJ-OoXSrLLdSy1YBlfxo9frtjCtt-dx057x3SlrDCDxXiNILrFlgVJW6cFzSUZYxGCoBUrfeqw9GQhWre8aIueiPRAQQbh_UbHD-MHlatISW1XYxqsLVFYmSqtiz-WTA3X16R0L3QT70UeMdAEUXuc9U6o8QUhBenCj4d2QQDvRsFbihvEO12gtXVNXy4bfyS7bB0JkIuuAeUHqGPQrT1YLijah_o7RcQPGtC4zyGsAQ2ZQ7TTn9hy5CLsdeywyptabxRa7wg8XR9S0rD07-iR3wdCfCFmtzncp1E2w4AXfcuOkqE89EyK_BbMuv5Vrg9ko1xBVw6qr9GnSWsj0F2Ynzq9HgIQf7I9JTddteFvheftKP36Qj8HrjAOeaZxZS56FoiOCJIPO7S91bwfhdS48njWe4dN2PTJeESpESyW_PirR7Odtkpl9CKIxxmYdrqTWIuewm8mkPC5LsSgtfnXO0VmV9YqU2fOPc1EbLDXQDAa2U7YHiqwkrn0gLVLrfaVe-nwNnzM2dBjuOgR9zCY3DJ0fp7mHDcHir08ncD5QwxA857toAObHuZnvbtlTYA1tLiHoL59zy9XAa0U6aPv3zbpneUoWV2lDCT6DqHfF59AcP16lqfRisGRamj8kJqOqIb5EGEhY6HsHUDUp6lrrFnnZSv75RR6ZDkE4ogi64=w803-h126-no?authuser=0)
- Create/Format Partition:

    mkdir /mnt/mfschunks1
    mdkir /mnt/mfschunks2
    chown -R mfs:mfs /mnt/mfschunks1
    chown -R mfs:mfs /mnt/mfschunks2

- Start chunk servers:

    systemctl enable moosefs-chunkserver
    systemctl start moosefs-chunkserver

Client installation:

- Install the client:

      yum install moosefs-client

- Create a directory and mount it:

      mkdir -p / mnt / mfs
      mfsmount / mnt / mfs -H 10.0.5.200

- Enable MooseFS Client automount during boot:

      vi /etc/fstab
      mfsmount /mnt/mfs fuse defaults, mfsmaster=mfsmaster.example.lan, mfsport=9421 0 0




# References

- https://moosefs.com/Content/Downloads/moosefs-3-0-users-manual.pdf
- https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/
- https://medium.com/@nimashandk94/dns-server-configuration-on-centos-575ff319af33
- https://www.server-world.info/en/note?os=CentOS_7&p=dns&f=1


