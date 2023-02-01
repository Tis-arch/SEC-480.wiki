For our vSwitch, we'll be using VyOS.

## Creation

We'll want to make this with 1 CPU, 1 GB of RAM, an 8 GB disk, two network adapters and the ISO in the DVD Drive to boot from. During the installation process, we shouldn't be too specific unless absolutely necessary. This is so we can create clones and a base snapshot to revert to incase anything breaks during this process.

## Commands

This is a direct list of commands I used. Their meanings are pretty direct. When in between creating rules, we should `commit` and `save` so we actually keep our rules in check. If we don't and screw something up, we'll have to discard everything since the previous commit. To begin, in `conf` mode:

To set up what our hostname should be...

`set host-name [HOSTNAME]`

These are MAC Addresses. Delete them for security purposes.

`delete interfaces ethernet eth0 hw-id`

`delete interfaces ethernet eth1 hw-id`

This will allow us to SSH into the firewall itself.

`set service ssh listen-address 0.0.0.0`

This is setting a static IP on our interfaces.

`set int(erface) eth(ernet) [INTERFACE NAME] address [ADDRESS WITH SUFFIX]`

This is setting up our next hop.

`set protocols static route 0.0.0.0/0 next-hop [NEXT HOP ADDRESS]`

DNS:

```
set system name-server [DNS SERVER ADDRESS]
set service dns forwarding listen-address [ADDRESS]
set service dns forwarding allow-from [ADDRESS]
set service dns forwarding system
```

NAT: 

```
set nat source rule 10 source address [ADDRESS WITH SUFFIX]
set nat source rule 10 outbound-interface [OUTBOUND INTERFACE]
set nat source rule 10 translate address masquerade
```