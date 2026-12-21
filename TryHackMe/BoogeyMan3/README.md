# Boogeyman 3 Room

<img src="images/boogeyman3.png" width="40%" alt="logo">

This is a writeup for the Boogeyman 3 room which can be found on TryHackMe.

If you want to try this room for yourself here is the link: https://tryhackme.com/room/boogeyman3

As with the previous Boogeyman labs, this room is about phishing. A user gets tricked into downloading a malicious file, and we need to uncover what happened.

## Investigation

The Boogeyman is back, and has compromised one of the employees of Quick Logistics LLC. An employee account was compromised and now its being used to target the CEO, Evan Hutchinson.
![email.png](images/email.png)


The security team received a report about a phishing email and investigated Evan's workstation. It turns out Evan opened an attachment from the compromised email account called **ProjectFinancialSummary_Q3.pdf**.
![PDF_File.png](images/PDF_File.png)

Additionally, the security team observed a file in the ISO payload.
![ISO_file.png](images/ISO_file.png)

Time to begin! This room requires the investigation to be done through Splunk which is provided by the lab.

What is the PID of the process that executed the initial stage 1 payload?

- 6392

To start, I tried searching for the file that was downloaded, and immediately I found these 2 logs:

![inital_command.png](images/inital_command.png)

![inital_command_2.png](images/inital_command_2.png)
We can see that the file was in fact opened, the Parent Process ID is **6392**, and we also have a **Powershell** and **xcopy.exe** command.

**xcopy.exe** is a windows command line utility tool that includes more features compared to the normal copy command. In this instance we can see that it was used to run this command:

>"C:\Windows\System32\xcopy.exe" /s /i /e /h D:\review.dat C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat

We can see that its trying to copy the contents of **D:\review.dat** into **C:\Users\EVAN~1.HUT\AppData\Local\Temp\review.dat**. The options being used are telling the command to copy non-empty directories, assume the destination folder if it doesn't exist, include all the subdirectories, and include any hidden files respectively.

We can also see in the logs that this command was run:

> "C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer

In the powershell command, we see that it is set to run daily at 6:00 and is named **Review**

If we look at logs later in the timeline we can find this network connection that was made using Powershell coming from **165.232.170.151:80**

![network_connection.png](images/network_connection.png)

Looking at the previous command that was found earlier, we know that `"C:\Windows\System32\rundll32.exe" D:\review.dat,DllRegisterServer` would have had to run, meaning it would appear as a Parent Command in the logs. I tried doing a search for this and found the following log:

![parent_result.png](images/parent_result.png)

This command ran another program called **FodHelper.exe**, which is concerning because it can be used to escalate privileges (MITRE ATT&CK T1548.002).

Since the attacker likely has higher privileges, that would mean the most obvious next step is to steal credentials first, so that incase the attackers get booted off the machine they can likely try again with a stolen account. 

To start, I tried searching for **mimikatz** because it is a popular tool for dumping credentials, and I find this:

![mimikatz.png](images/mimikatz.png)

We now know that **mimikatz** is being used, so I tried searching for mimikatz to see what it has done so far and we see that an account was dumped named **itadmin**, along with a hashed password **F84769D250EB95EB2D7D8B4A1C5613F2**

![mimikatz_result.png](images/mimikatz_result.png)

Later in the attack we can then see that a file named **IT_Automation.ps1** was copied:

![IT_automation.png](images/IT_automation.png)

A minute after this file is copied, we see that an account was created with the name **allan.smith** with the password **Tr!ckyP@ssw0rd987**. We can also see in the **-ComputerName** option that **WKSTN-1327** is used.

![allansmith.png](images/allansmith.png)

Continuing the mimikatz search I also found more credentials, this time for an account named **administrator** with the password hash **00f80f2538dcb54e7adc715c0e7091ec**

![mimikatz_credential_dump.png](images/mimikatz_credential_dump.png)

After all of these account dumps, the attacker tried downloading a remote file from `http://ff.sillytechninja.io/ransomboogey.exe` to likely execute malware here:

![ransomboogey.png](images/ransomboogey.png)