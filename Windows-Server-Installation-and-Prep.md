# Install on ESXi

We've gone through installing VMs on ESXi with setups before, but to go over the specifications with a Windows server VM after installing the .iso file to your ISO folder:

* Windows Server 2019 64 Bit
* 2 CPUs, 4096 MB
* 90 GB of storage (in our case, anyway.)
* Thin Provisioning
* Put on the default VM network, not the one we created.
* Connect to Datastore ISO File through the DVD drive.
* Go through the install process on the VM, Windows Server 2019 Standard (DESKTOP)
* Custom Install

Simply move through on here, and we have a start. Log in and start PowerShell as Admin.

# Server Config Via PS

## sconfig

This gets its own section since it has a menu. Set updates to Manual, set the Date and Time, then Download and Install All updates. While this goes on, perfect time to configure other machines or get some food, it will take a while.

## VMware Tools and Prep Script

After the update finishes, go to your ESXi page, and open the dialog menu for the server. Under Guest OS, Install VMware Tools. Navigate to the DVD Drive in the machine and go through the install wizard.

Back in PowerShell, I used the following script for extra prep: `https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1`

Run the following, or save this in a notepad.

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
#Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Set-ExecutionPolicy RemoteSigned
```
If you save these commands to a .ps1 file, you'll likely need to `Unblock-file` that file and may need to take the final two lines and run them again, since they come after a potential restart. Remove the CD-ROM afterwards and take that base snapshot.

## Post Base Net Config

Change the network to our 480 WAN.

In Powershell:

```
Rename-Computer -NewName "dc1" -DomainCredential Domain01\deployer -Restart
Get-NetIPConfiguration 
```
**TAKE NOTE OF THE INTERFACE INDEX.**

```
New-NetIPAddress -InterfaceIndex [INTERFACE INDEX NUMBER] -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2
Set-DnsClientServerAddress -InterfaceIndex [INTERFACE INDEX NUMBER] -ServerAddresses 10.0.17.2
Get-NetIPConfiguration
```

Should look something like this: 

![image](https://user-images.githubusercontent.com/71024428/220211435-f52bcc7b-4095-4abd-8714-28a86121c21f.png)
