**I've been falling a bit behind timewise, so I've been working with a study buddy (until we got to working with our own codes), one Sarah-F for help authoring this. [Their GitHub can be found here.](https://github.com/Sarah-F/NET-SEC-SYS-480-DevSecOps)**

# Installing VSCode to XUbuntu

This is first assuming that we have PowerShell on an XUbuntu machine, which we do from the last milestone. Make sure you are in the default directory for terminal in this case, and type `pwsh` to start PowerShell.

Install VSCode with `sudo snap install code --classic`.

Next, we install git, as demonstrated here.

![image](https://user-images.githubusercontent.com/71024428/222023833-72db71d8-66fa-4d2d-bbab-45b7158ace1a.png)

After configuring, change to the directory you added on the terminal. Once you've connected Git, `.code` will open VSCode straight from the line.

# The Module

This module mostly consists of using PowerCLI to create a script. In VSCode, we open the .psm that we added.

![image](https://user-images.githubusercontent.com/71024428/222031291-4d947d33-16ed-400b-9ce1-b8d6994b1577.png)

Do something like this after creating a function to run it in PowerShell. See how the profile points to the path of the module. By running $profile, we create a profile for VSCode to remember out directory to navigate to, if we send the proper command.

![image](https://user-images.githubusercontent.com/71024428/222033858-9f4f8194-2075-487b-b170-582deee45956.png)

This is how we import a module to run with a simple keyword. Next, let's add one that can connect to our VCenter server!

![image](https://user-images.githubusercontent.com/71024428/222036664-795fb4cc-3856-46ab-ace6-c922a4a9b0b7.png)

We can spiral these off to create clones of our VMs with PowerCLI. We can do this by working in tandem with the 480 driver utility created here, as well as the .json for saving our settings.

# You can check my revisions but I forgot to drop the finished image in the video, oops.

![image](https://user-images.githubusercontent.com/71024428/222049352-95cad507-648b-4ac1-b2f5-aa32016f19fb.png)

