# Changing ip in Ubuntu: 
 nano /etc/netplan/00-installer-config.yaml
 then enter the following 
 network:
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - ipaddr/subnet
      routes:
       - to: default
        via: defaultGateway
      nameservers:
        Addresses:
          - DnsServer
   version: 2
exit then: sudo netplan apply

# how to change hostname
got to etc/cloud/cloud.cfg
change hostname from false to true
save and exit
sudo hostnamectl-hostname (hostname)
sudoedit /etc/hosts > edit ubuntu to your selected hostname
done




