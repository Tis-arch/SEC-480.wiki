## Installing on Physical Server

For reference, we used a SuperMicro Visor server. These already had addresses on them to navigate to.

After using a browser to navigate to the IP, we can modify the server. We're going to need to force a specific boot order to install ESXi, as we're installing it from a USB device. To do so, navigate to the Remote Control tab and select iKVM/HTML5.

![image](https://user-images.githubusercontent.com/71024428/215935585-6c65f993-2850-4a77-b6b7-51d909295499.png)

When we boot the console, we'll have to quickly hit/mash/whathaveyou F11 to reach the boot menu, and launch from the device.

![image](https://user-images.githubusercontent.com/71024428/215935677-bd9e8bf4-aed1-4c5c-8237-737a2ad8e2f1.png)

Mine was General UDisk 5.00. Configuration is generally very straightforward, just overwrite where you wish to store the OS.

![image](https://user-images.githubusercontent.com/71024428/215935895-adb89e01-cc8e-429d-b1cf-ae9fda97a48a.png)

Make sure to read any warnings, you will likely run into one that tells you that the CPU the device uses may not be supported in future releases. This won't matter for now, so keep an eye on the updates.

After you complete the install process from here, you should be able to remove the flash device.

![image](https://user-images.githubusercontent.com/71024428/215936134-cbb5df2c-f130-4bb7-b47c-870ba5f154f0.png)

As we boot into ESXi, DHCP will most likely fail. Through F2, we can assign a static IP address, a hostname, among other things. Make sure to have your network adapters connected to the device.

From this point, we can move to the device's IP on a browser.

![image](https://user-images.githubusercontent.com/71024428/215936455-28b03168-e912-4ef1-8efe-a5e8d51f11f0.png)

This should be something close to what you see after logging in.

## Configs in ESXi

### Datastore

To create a system on ESXi to store files (ISOs in this case) in, right-click **Storage** and create a new datastore. We'll use VMFS, and select the disk that you want to store it on. You can use as much space as you wish, and name it.

In here, you can upload files to the system from whatever device you're using to remote in. Creating any directories here will place them at /vmfs/volumes/storename/directoryname on the local file system.

### vSwitch Creation

Under **Networking** and **Virtual Switches**, create a new vSwitch and remove the uplink. We're doing this since we will be linking later in the switch itself. Create a port group in **Networking** and add it to the switch we just made. As well, make sure the port group isn't part of any physical interfaces.

### VM Creation

Right-click on **Virtual Machines** and create a new VM. When selecting the OS, we should make it compatible with ESXi 7.0. This should allow us to migrate any VMs to other hosts without problems (hopefully) (may not apply in like 7 years).

Select where you want to install the machine and configure the hardware. For storage purposes, we should use thin partitioning, and use the VM Network at the start to allow the ability to reuse the machine. As well, set the CD/DVD Drive to your ISO, located in the Datastore.

### SSH

To allow us to SSH into our ESXi filesystem, Enable Secure Shell under Actions>Services, located on the landing page for the host.