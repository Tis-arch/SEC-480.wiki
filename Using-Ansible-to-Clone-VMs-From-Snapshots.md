# Setting up POWERCLI

PowerCLI doesn't need to be capitalized, but it just seems like it needs to be yelled from the top of your lungs. Anywho:

## Ansible
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

## Powershell Command Line Dependencies and Libraries

```
sudo snap install powershell --classic
pwsh #Open Powershell
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

## Connect 2 VCenter

```
$vcenter="vcenter.john.local"
Connect-VIServer -server $vcenter
```

![image](https://user-images.githubusercontent.com/71024428/218894578-81aa090a-8f38-43f6-bf8c-107c79de14be.png)

These will enable us to operate VCenter through PowerShell. Doesn't that sound **fun?**

# Code I Used

[Here is the code I used in PowerShell with Ansible.](https://github.com/Tis-arch/SEC-480/blob/main/vmcloner.ps1)

The code itself is rudimentary and will be improved for later use, since it only functions now if you manually edit its text. I plan to have those at least be a user-entry field or three.



