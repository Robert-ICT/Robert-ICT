## Active Directory Setup

I'll be covering the configuration of the Active Directory.

### VMware tools

After installing Windows server 2022 the first thing I did was install VMWare tools. This allows for better performance for the virtual machine as well as adding several features that make using the VM easier such as drag and dropping files.

For the installation I'll be using the complete installation option.

<img src="images/vmware_tools.png" alt="vmware tools installation">

### IP Configuration

I'll be configuring the IP address for the active directory. For this machine I chose **192.168.50.20** as the machine, **255.255.255.0** as the subnet, and **192.168.50.1** as the default gateway.

<img src="images/active_directory_ip.png" alt="ip address for active directory">

### Active Directory

Time to set up the active directory. We need to use **Add Roles and Features** to get started.

I used the default settings until the **Server Roles** section, here I selected **Active Directory Domain Services** and **DNS Server**. The first role will allow for information about objects on the network to be stored and will make finding this information easier for authorized users. The second role will allow for the VM to advertise to other machines using a domain rather than an IP address.

<img src="images/server_roles.png" alt="server roles">

I used the default settings for the next few tabs to install the roles selected. Once this is done, it is time to configure the Active Directory Domain Services. This can be found by clicking the flag icon in the top right.

<img src="images/select_flag.png" alt="select the flag">

For this page I selected **Add a new forest** and chose the root domain name **homelab.local**.

<img src="images/ADDS_config_1.png" alt="ADDS configuration page 1">

After inputting these configurations I click through the setup.

Now that the Active Directory is set up, I'll be adding a user for the Windows 11 machine to use. This is done by going to **Active Directory Users and Computers** and adding a new user

For the new user being created I went with **Joe Smith** for the name.

<img src="images/new_user.png">

For now this will be the configuration for the Active Directory machine, and we can now move onto the Windows client.