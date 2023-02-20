# Active Directory Domain Services

By now you can either work from the Windows machine or SSH from the previously made Xubuntu machine.

```
Add-WindowsFeature AD-Domain-Services
Install-ADDSForest -DomainName john.local -InstallDNS
```
![image](https://user-images.githubusercontent.com/71024428/220211501-758ac0f4-56ca-4e99-b534-72047b8670f7.png)

```
New-ADUser -Name Wayche-ADM -AccountPassword(Read-Host -AsSecureString AccountPassword)`
| Enable-ADAccount
Add-ADGroupMember -Identity "Domain Admins" -Members Wayche-ADM
```

This created a forest, and a user we made for administrating the domain.

# DNS

Use the following for the Domain Name Server configs at your leisure. You can remove anything in the quotations and replace it with your own names or octets.

* ADD NETID

`Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”`

* ADD "A" RECORD

`Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "john.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 

* ADD "PTR" RECORD

`Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "john.local"`

* REMOVE RECORD (May vary slightly depending on type of record)

`Remove-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType "PTR" -Name "3" -RecordData "vcenter.john.local"`
