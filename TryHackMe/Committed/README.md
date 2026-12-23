# Committed Room

<img src="images/committed.png" width="40%" alt="logo">

This is a writeup for the Committed room which can be found on TryHackMe here: https://tryhackme.com/room/committed

One of the developers has accidentally committed sensitive code, and we don't remember when or where, so lets track it down!

## Investigation

To start, we begin with the repository which we unzip here:

![repository.png](images/repository.png)

We now have the repository, so it's time to search!

![unzip_repository.png](images/unzip_repository.png)

Since we know the sensitive code was committed, we can use the **log** feature in **git** to view all changes made.

below I use the command `git log -all -p`

**-all** will give us every commit made in the output, and **-p** will give the outputs more detail into the commits

![git_all.png](images/git_all.png)

After sifting through the commits I found this:

![result.png](images/result.png)

Overall, a nice room to demonstrate some features in git!