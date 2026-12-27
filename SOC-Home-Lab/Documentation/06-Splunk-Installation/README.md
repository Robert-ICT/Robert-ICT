## Splunk Installation

This section will cover how splunk was set up on the linux machine.

I'll be skipping over the installation process of the ubuntu server because there weren't any special configurations that needed to be made. In some of the screenshots you will notice I installed a GUI for the operating system, I do remove this later because I realised it wasn't needed for the operating system and was wasting resources which should be allocated to the SIEM.

To begin installing Splunk we need to get an installer. Since the virtual machine doesn't have access to the internet, the installer will need to be installed on my machine and then a shared folder will need to be created containing the installer.

Below you can see the shared folder I used.

![img.png](images/vmware_settings.png)

To mount the shared folder to the virtual machine, I used `vmhgfs-fuse` which is a VMWare tool for mounting shared folders from the host (host referring to the machine running the hypervisor).

![img.png](images/commands.png)

This is copying the installer from the shared folder to the home directory:

![img_1.png](images/copy.png)

Installing Splunk:

![img.png](images/installing_splunk.png)

Signing in to the splunk account and starting splunk:

![img.png](images/splunk_account.png)

I set the username to **Administrator** in the setup in the previous step.

Now that the installation is completed, we can check the status and see that splunk is now running:

![img.png](images/splunk_running.png)