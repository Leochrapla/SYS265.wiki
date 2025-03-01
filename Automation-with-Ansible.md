# How to Setup Keygen and Sharing

* Generate key:```ssh-keygen -t rsa -b 4096```   
* Copy the key over:  ```ssh-copy-id <User>@<Computer>```   
done   
# Setup Passwordless Login
do not run any of these commands in root!!!   
I generated the key with root, and the Deployer user was unable to access the keys   
* generate the key: ```ssh-keygen```   
* copy the key to the other boxes: ```ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@<computer>```   
* start the agent: ```eval $(ssh-agent)```   
* add a timer for passwordless login: ```ssh-add -t 14400```  
done



