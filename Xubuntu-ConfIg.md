## Creation

We'll be creating this virtual machine with 2 CPUs, 3GB of RAM, and 32GB of Disk, as well as loading the ISO from the DVD Drive.

## Installation

Installation is very easy, just go with the straightforward download.

A script was ran to fix MAC addresses duplicating once the install finished and a reboot was done. In the terminal window, `wget https://github.com/gmcyber/rangecontrol/blob/main/src/scripts/base-vms/` as root. Clean the root directory after that of everything but snap.

Shut the machine down and remove the ISO from the DVD Drive. As well, put it on our created network, and turn it back on. In the state that it's in (once we create a new named sudo user), we can use it to clone from later.