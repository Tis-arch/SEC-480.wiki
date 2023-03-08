**Do this after the AD DS and DNS server configs.**

# Install

These are with the assumption that you have a VMware VCSA .iso file in the server's storage. Mount it to your Xubuntu or otherwise machine, navigate to the lin64 directory in your terminal, and run ./installer.

Accept the terms and enter the IP of your ESXi host, as well as your login credentials. Stick with the defaults through here and enable Thin Disk Mode for partitioning, set up the network settings, and deploy.

![image](https://user-images.githubusercontent.com/71024428/221349358-e3ca7a67-2226-483b-a25d-de12d0d58991.png)

![image](https://user-images.githubusercontent.com/71024428/221349371-12a7c3b2-9c71-416d-8d15-ac751b1db3a3.png)


After this, you'll have to configure NTP and synchronize with NTP servers.. I personally used pool.ntp.org

Create your new SSO domain and finish things up. Now you have VCenter running, but now we need to add a Data Center to properly connect ESXi.

# Add Data Center

Once you navigate to VCenter, and click New Datacenter. Run through the steps by entering your SSO creds and use any lisence you have or use the evaluation. If DNS has been properly configured up until now, this is as straightforward as it gets.