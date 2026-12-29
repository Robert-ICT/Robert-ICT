## Sysmon Installation

This section will cover the installation of **Sysmon** for both Windows Machines. We want to install Sysmon because the default windows event viewer doesnt log all the actions we would want when performing an investigation, and event viewer has many ID's to keep track of which can be confusing at times. Sysmon fixes this by logging important actions on the device its on, such as processes, logins, and network connections.

Before we can start we need to install sysmon + a configuration file.

We can find the sysmon installer here: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

For the config file, I'll be using SwiftOnSecurity: https://github.com/SwiftOnSecurity/sysmon-config/blob/master/sysmonconfig-export.xml

### Windows AD

To start, I extracted the sysmon contents into the local disk in a folder named Sysmon

![sysmon_directory.png](images/sysmon_directory.png)

Using command prompt I ran `.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml` in the Sysmon directory we created:

![windows_ad_sysmon_install.png](images/windows_ad_sysmon_install.png)

To confirm Sysmon is installed and running I'm going check using Powershell

I used this command to check: `Get-Service Sysmon64`

![sysmon_running_ad.png](images/sysmon_running_ad.png)

We can see that Sysmon is now installed and running!

### Windows 11 Machine

For the Windows 11 machine I follow the same procedure as the Active Directory, no differences here:

![windows_11_sysmon_install.png](images/windows_11_sysmon_install.png)

Check to see that Sysmon is running:

![sysmon_running_windows_11.png](images/sysmon_running_windows_11.png)