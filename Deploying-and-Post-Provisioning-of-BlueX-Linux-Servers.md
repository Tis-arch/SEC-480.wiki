Last time, we automated provisioning. We'll be adding some more VMs to our network.

## DHCP on VyOS

Using the firewall made last time for our network, we'll make a pool on our switch. We can use a command on the machine itself, but we're here to do it remotely. Here is some code that will retrieve the version info of our server, and apply the commands. Also from last time, I changed the format of my file. Setting this up allows us to create and provision linked clones with new IPs with ease.

## Aside from that...

There's not much new this lab, aside from new code. Like last time, we create playbooks and inventories, now for our new Rocky systems, and push them via Ansible and our previously established driver which creates linked clones from the base snapshot of our first Rocky.