# AD-GPO Tech Journal
to start off, i could not ssh into ad01-leo so i installed OpenSSH. it did not work. 
1. install openssh with powershell: ```Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0```  
2. enable startup  
* ```Set-Service sshd -StartupType Automatic```   
* ```Set-Service ssh-agent -StartupType Automatic```   
3. start services   
* ``` Start-Service sshd```   
* ``` Start-Service ssh-agent```   
the issue was i was logging into the wrong account, needed to log into leo.chrapla.adm not leo
## Creating Software Deploy OU + extras Via Powershell
 1. Create the OU   
* ```New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=leo,DC=local"```   
2. Move wks01-leo to the OU   
* ```Move-ADObject -Identity "CN=wks01-leo,CN=Computers,DC=leo,DC=local" -TargetPath "OU=Software Deploy,DC=leo,DC=local"```    
3. Move your regular named account (leo) to the new OU. Make sure that you are using the distinguished name    
* ```Move-ADObject -Identity "CN=leo,CN=Users,DC=leo,DC=local" -TargetPath "OU=Software Deploy,DC=leo,DC=local"```   
4. Delete the test OU   
* ``` Remove-ADOrganizationalUnit -Identity "OU=Test,DC=leo,DC=local" -Confirm:$false```   

## Creating a Software Share with a GPO to Share puTTY
First, you need to add the role "File Server Resource Manager" on mgmt through server manager    
* Server manager > All Servers > MGMT > Add Roles and Features   
* Features> File and Storage Servers > add File Server Resource Manager 
* Finish installation   
1. download the most recent puTTy installer    
2. create a share named "Software" and put puTTY .msi in it   
* Server Manager > File and Storage Services > Shares > New Share > SMB Quick Share > MGMT Server   
* go to downloads > right click putty.msi file > copy    
* go back to shares, right click Software share, Paste puTTy.msi file   
3. go to wks01-leo, Network, and type in the following path: ```\\mgmt01-leo\Software```   
4. Done! 

## GPO Creation 
1. start off with adding the Group Policy Management feature on mgmt   
* Server manager > All Servers > MGMT > Add Roles and Features > Features > Group Policy Management > install   
2. navigate to All Servers > Tools > Group Policy Management   
* Forest > Domains > leo.local > Right Click Software Deploy > Create a GPO in this domain > Name: Deploy SW   
* Right Click Deploy SW > Edit > Computer Configuration > Policies > Software Settings > Right Click Software installation > New > Package > input file share path (\\mgmt01-leo\Software) > select puTTY File  
![image](https://github.com/user-attachments/assets/430a4a65-9448-4e55-b4b8-c0f29ee087c3)    
3. on wks01-leo, open cmd > gpupdate /force > yes to restart     
4. login with your named user (leo) and it should show puTTY installing during restart   
5. puTTY is installed   
### Demonstrating Completetion Using Event Viewer   
1. on wks01, Search > Event Viewer > Windows Logs > Application > Filter Current Log   
2. Event level: information > Event Source: Application Management Group Policy > replace <All Event IDs> with 302   
this should show only the successful installation.   
to do the same on powershell, run: ```Get-EventLog -LogName System -InstanceID 302```   

Done!!!














