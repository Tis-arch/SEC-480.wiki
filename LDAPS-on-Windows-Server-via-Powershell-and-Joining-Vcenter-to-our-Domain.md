# Starting on DC1

On my windows server, DC1, I installed LDAPS with the following:
```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CACommonName "dc1" -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 5
```

![image](https://user-images.githubusercontent.com/71024428/218331612-c4ae37be-cfa3-4531-9b9a-b3a191c38b65.png)

Reboot after this goes through. PowerShell loves error codes, by the by. It will pop up with one often, but if it's 0, then you're in the clear.

# Join VCenter to the Domain

With VCenter, we can join it in the menu up in the top left, under Administration, and navigated then to Single Sign On>Configuration.

![image](https://user-images.githubusercontent.com/71024428/218334050-c7d05596-cc35-4da6-813a-3407aee2b159.png)

Type in the requested details, and reboot VCenter. From the GUI we can navigate to it via our browser, hitting actions and rebooting it, or we can SSH into it if we enabled it, and reboot it from bash.

Returning back to our Domain Controller, we can organize our users a bit while VCenter is rebooting (it will take a while, believe you me.) In Users and Computers in our AD DS server, we can create some Organizational Units (AUs) and establish a structure. I made a folder for the class, then "Accounts", then "Service Accounts" under that for users not meant to be logged into on the machine. In any case, **create a user, vcenterldap** to use for the connection process, since we're still not done.

![image](https://user-images.githubusercontent.com/71024428/218888255-64d2730d-70db-403e-92a0-3247f4759c3d.png)

![image](https://user-images.githubusercontent.com/71024428/218888461-0fe154a5-affc-4046-b11d-e831de76d309.png)

# Obtaining a Cert: XUbuntu 

I'm running the VCenter server on an XUbuntu machine, so we'll paste the following into the terminal to get our cert to help handshake with our Domain Controller.

`openssl s_client --connect dc1.john.local:636 -showcerts`

![image](https://user-images.githubusercontent.com/71024428/218887739-e30bc4b9-ed8f-4156-aa63-d4e50fd9ffb5.png)

Once we have done this, go back to Single Sign On and select Identity Provider, to add an Identity Source. We'll be going with Active Directory over LDAP.

![image](https://user-images.githubusercontent.com/71024428/218890058-3a0db48c-f858-4ad3-9712-3e1784c6f423.png)

With all that connected, we can find the user we made, and give them permissions, as well as adding our Admin user to the groups we have. This will allow us to log in as our Domain Admin!

![image](https://user-images.githubusercontent.com/71024428/218892055-9d792766-d74d-4ffd-84fc-0721e5ba6444.png)

![image](https://user-images.githubusercontent.com/71024428/218892169-6352a01d-fdfa-455f-a80c-4f9fb6182d95.png)
