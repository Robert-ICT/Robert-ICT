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

