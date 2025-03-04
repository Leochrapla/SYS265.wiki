# How to Setup Keygen and Sharing
to make deployer's terminal bash: sudo chsh -s /bin/bash deployer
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
# Playbooks within Ansible + webmin
ansible galaxy allows you to create playbooks, which allows you to download files and programs easily.  
to install webmin using a playbook: ```ansible-galaxy install semuadmin.webmin -p roles/```   
playbooks use the .yml extension, and use two spaces for indentation, not tab
to execute a playbook use ```anbile-playbook -i inventory.txt <target playbook>

## Windows Automation 
Openssh was not installed, so make sure to follow the following steps to fix it:   
1. Download the latest release of openssh: https://github.com/PowerShell/Win32-OpenSSH/releases  
2. ```Unblock-File .\Downloads\OpenSSH-Win64.zip```
3. ```Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .```(. saves it to current location)
4. ```Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'```
5.```&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX```   
6. ```C:\OpenSSH-Win64\install-sshd.ps1```  
7.Configure startup   
* ```&sc.exe config sshd start= auto```   
*  ```&sc.exe config ssh-agent start= auto```   
8. Start services   
* ```&sc.exe start ssh-agent```   
* ```&sc.exe start sshd```   
9. navigate to ```firewall>advanced firewall settings> new rule>``` and allow port 22 for inbound and outbound.   
10. finally, set Powershell to default shell for ssh:   
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
`
[Reference ](https://www.saotn.org/posts/install-openssh-in-windows-server#google_vignette)     

I have run into an issue with wks01 not working, despite running these config settings. they worked for mgmt01  

# Installing Chocolatey
I had multiple issues with this, so i went the manual route of installing it on wks01 and mgmt01. here is the command to install it: ```Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))```    
it required multiple reboots 

This lab caused me many errors, starting with a DNS error that had me pulling my hair out and threatening to nuke the VM. After figuring out that I had not added a "nameservers:" section in my ```00-installer-config.yaml``` to specify my domain, it worked. Things went relatively smoothly until OpenSSH, which was not installed. I did some research until I found a workaround. The one error that remained an issue was the wks01 PowerShell problem. When I attempt to SSH into it or use Ansible, I get a password denied error. This makes no sense, as I can use the same credentials to log in directly. I am still diagnosing this issue. 

   




