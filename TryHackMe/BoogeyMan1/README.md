# Boogeyman 1 Room

<img src="images/boogeyman.png" width="40%" alt="logo">

This is a writeup for the Boogeyman 1 room which can be found on TryHackMe.

If you want to try this room for yourself here is the link: https://tryhackme.com/room/boogeyman1

This room is about analysing Tactics, Techniques, and Procedures executed by a threat group, starting from initial access to achieving their objectives.

The premise follows a person/group referred to as the **Boogeyman** and has sent a phishing email to Julianne containing a malicious document. She tried opening the document and her workstation has become compromised. So lets investigate!

## Email Analysis

Let's check out the email that caused the attack. For this I'll be using Thunderbird to view the email.

<img src="images/email.png" alt="email">

We can see the email is from **agriffin@bpakcaging.xyz** and sent to **julianne.westcott@hotmail.com**



What is the name of the third-party mail relay service used by the attacker based on the DKIM-Signature and List-Unsubscribe headers?

What is the name of the file inside the encrypted attachment?

What is the password of the encrypted attachment?

Based on the result of the lnkparse tool, what is the encoded payload found in the Command Line Arguments field?


## Endpoint Security

What are the domains used by the attacker for file hosting and C2? Provide the domains in alphabetical order. (e.g. a.domain.com,b.domain.com)

What is the name of the enumeration tool downloaded by the attacker?

What is the file accessed by the attacker using the downloaded sq3.exe binary? Provide the full file path with escaped backslashes.

What is the software that uses the file in Q3?

What is the name of the exfiltrated file?

What type of file uses the .kdbx file extension?

What is the encoding used during the exfiltration attempt of the sensitive file?

What is the tool used for exfiltration?

## Network Traffic Analysis

What software is used by the attacker to host its presumed file/payload server?

What HTTP method is used by the C2 for the output of the commands executed by the attacker?

What is the protocol used during the exfiltration activity?

What is the password of the exfiltrated file?

What is the credit card number stored inside the exfiltrated file?

