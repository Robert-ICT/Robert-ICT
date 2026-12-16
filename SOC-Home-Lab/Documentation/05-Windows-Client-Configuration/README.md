## Windows 11 Configuration

As stated previously, the Windows 11 version being used is Windows 11 Enterprise edition. This is because this version of windows is built to be managed by an IT management system and have strict controls.

I'll be skipping the installation process because I used the default settings.

Once the machine is running, I set the IP address to **192.168.50.30**, the subnet to **255.255.255.0**, and the DNS server to **192.168.50.20** (the active directory).

<img src="images/IP_config.png" alt="IP config">

I went to the About section in system and clicked **Domain or workgroup**. I then clicked **Change** and entered the following details.

<img src="images/joining_the_AD.png" alt="joining the active directory">

After clicking **OK** the computer will now join the Active Directory. This will restart the machine.

After the machine boots up again we can log into the **Joe Smith** account that was created in the previous section. Once I logged in I installed VMware Tools like with the Active Directory.