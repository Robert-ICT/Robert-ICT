## Network Configuration

For security, I'll be isolating all 3 machines from connecting to the internet to prevent the possibility of a possible third party connection for when I run several types of detection/vulnerability tests. Because of this the lab will be designed with this limitation in consideration.

### Configuring the Network

To start configuring a network I went to **Virtual Network Editor**

<img src="images/step_1.png" alt="step 1">

After clicking on the button I clicked on **Add Network** and used VMnet2 for the name. I unticked the DHCP check box because I want to manually configure IP addresses myself, and I also selected **Host-only** so that the Virtual Machines couldn't connect to the internet. I chose the IP **192.168.50.0** with the subnet mask of **255.255.255.0**

<img src="images/network_config.png" alt="network">

Once this was done, I added VMnet2 to the network adapter for each virtual machine.