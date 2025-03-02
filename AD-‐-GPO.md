# AD-GPO Tech Journal
to start off, i could not ssh into ad01-leo so i installed OpenSSH. It worked this time, thank god   
1. install openssh with powershell: ```Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0```  
2. enable startup  
* ```Set-Service sshd -StartupType Automatic```   
* ```Set-Service ssh-agent -StartupType Automatic```   
3. start services   
* ``` Start-Service sshd```   
* ``` Start-Service ssh-agent```   

## Creating Software Deploy OU + extras Via Powershell
 
