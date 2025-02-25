# Changing ip in Ubuntu: 
 nano /etc/netplan/00-installer-config.yaml
 then enter the following 
 ```
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - <ipaddr/subnet>
      routes:
        - to: default
          via: <defaultGateway>
      nameservers:
        Addresses:
          - <DnsServer>
        search 
          - <domain>
   version: 2
```
exit then: sudo netplan apply

# how to change hostname
got to etc/cloud/cloud.cfg
change hostname from false to true
save and exit
```
sudo hostnamectl-hostname (hostname)
sudoedit /etc/hosts > edit ubuntu to your selected hostname
```
done

# installing docker
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04 
# installing Wordpress using Docker
https://github.com/docker/awesome-compose/tree/master/wordpress-mysql





