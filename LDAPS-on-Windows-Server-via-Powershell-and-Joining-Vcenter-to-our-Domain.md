![image](https://user-images.githubusercontent.com/71024428/218331612-c4ae37be-cfa3-4531-9b9a-b3a191c38b65.png)

![image](https://user-images.githubusercontent.com/71024428/218334050-c7d05596-cc35-4da6-813a-3407aee2b159.png)

![image](https://user-images.githubusercontent.com/71024428/218887739-e30bc4b9-ed8f-4156-aa63-d4e50fd9ffb5.png)

![image](https://user-images.githubusercontent.com/71024428/218888255-64d2730d-70db-403e-92a0-3247f4759c3d.png)

![image](https://user-images.githubusercontent.com/71024428/218888461-0fe154a5-affc-4046-b11d-e831de76d309.png)

## Enabling LDAPS

![image](https://user-images.githubusercontent.com/71024428/218890058-3a0db48c-f858-4ad3-9712-3e1784c6f423.png)

![image](https://user-images.githubusercontent.com/71024428/218892055-9d792766-d74d-4ffd-84fc-0721e5ba6444.png)

![image](https://user-images.githubusercontent.com/71024428/218892169-6352a01d-fdfa-455f-a80c-4f9fb6182d95.png)

## Wrapping up VCenter Join

### Ansible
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

### Powershell Command Line Dependencies and Libraries

```
sudo snap install powershell --classic
pwsh #Open Powershell
Write-Host $PSVersionTable
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

![image](https://user-images.githubusercontent.com/71024428/218894578-81aa090a-8f38-43f6-bf8c-107c79de14be.png)


