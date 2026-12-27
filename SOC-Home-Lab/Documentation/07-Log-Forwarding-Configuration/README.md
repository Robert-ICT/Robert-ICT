## Log Forwarding Configuration

This section will cover how the 2 Windows machine's will be sending logs to the Linux machine.

To do this we need a splunk forwarder, which we can find on the splunk website here: https://www.splunk.com/en_us/download/universal-forwarder.html

After installing this file, I dropped both installers into both of the desktops of the Windows machines.

### Windows Active Directory

I went through the default settings up to this point, where I put in **192.168.50.10:9997** as the receiving indexer (the SIEM IP and port number).

![windows_ad_splunk_forwarder.png](images/windows_ad_splunk_forwarder.png)

After creating letting the installer run it will create new configuration files on the machine which we will need to change. You can find the configuration folders in: **C:\Program Files\SplunkUniversalForwarder\etc\system\local**

In this folder we need to edit the **inputs.conf** and **outputs.conf** files. If you're following along and dont see these files you will need to create them yourself in a text editor.

![windows_ad_configuration.png](images/windows_ad_configuration.png)

Below you can see the contents of each file

#### inputs.conf
```
[WinEventLog://Security]
disabled = 0
index = windows

[WinEventLog://System]
disabled = 0
index = windows

[WinEventLog://Application]
disabled = 0
index = windows

[WinEventLog://Directory Service]
disabled = 0
index = windows

[WinEventLog://DNS Server]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
```

In this file we collect windows event logs in Security, System, Application, Directory Service, DNS Server, Powershell, and Sysmon. Although Sysmon hasn't been installed yet, I'm still including because we will be installing it in the later sections. You may also notice that I have set all stanza's index to windows except for sysmon, I did this because sysmon isn't Windows native and I wanted to avoid possible confusion.

#### outputs.conf
```
[tcpout]
defaultGroup = primary_indexer

[tcpout:primary_indexer]
server = 192.168.50.10:9997
```

In the **outputs.conf** file, I use **tcpout** which makes the forwarder use TCP when sending out data. For simplicity, I made the default group name **primary_indexer**. I then set the server to use **primary_indexer** to use these settings.

Time to move onto the Windows 11 Machine!

### Windows 11 Machine

I follow the same procedure for installing the splunk forwarder as the Active Directory. However, I do make a small change in the **inputs.conf** file. You can find these files in this directory: **C:\Program Files\SplunkUniversalForwarder\etc\system\local**

#### inputs.conf
```
[WinEventLog://Security]
disabled = 0
index = windows

[WinEventLog://System]
disabled = 0
index = windows

[WinEventLog://Application]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = windows
evt_resolve_ad_obj = 1

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
evt_resolve_ad_obj = 1
```

For the **inputs.conf** file, I index Security, System, Application, Powershell, and Sysmon. I set the **evt_resolve_ad_obj** variable to true for both Powershell and Sysmon. I do this because the Windows 11 machine will have more users in the future and setting this variable to true will tell the splunk forwarder to include usernames in the logs.

#### outputs.conf
```
[tcpout]
defaultGroup = primary_indexer

[tcpout:primary_indexer]
server = 192.168.50.10:9997
```

The **outputs.conf** file is the same as the Active Directory.

