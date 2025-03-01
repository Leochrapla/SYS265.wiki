# How to Setup Keygen and Sharing

* Generate key:```ssh-keygen -t rsa -b 4096```   
* Copy the key over:  ```ssh-copy-id <User>@<Computer>```   
done   
# Install Ansible
''' sudo apt install ansible sshpass python3-paramiko```
# Setup Passwordless Login
do not run any of these commands in root!!!   
I generated the key with root, and the Deployer user was unable to access the keys   
* generate the key: ```ssh-keygen```   
* copy the key to the other boxes: ```ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@<computer>```   
* start the agent: ```eval $(ssh-agent)```   
* add a timer for passwordless login: ```ssh-add -t 14400```  
done 
 # Basic Ansible Use
ansible can read from files using ```-i```   
if you add a few hosts to a file, you can ping them all in one command by doing the following   
```echo <hostname> >> inventory.txt```   
ping the hostnames added: ```ansible all -m ping -i inventory.txt```
you can also use other commands such as hostname, id, whomai in place of ping   
categorize files by using ```[<categorynamehere>]``` within your inventory.txt file
   




