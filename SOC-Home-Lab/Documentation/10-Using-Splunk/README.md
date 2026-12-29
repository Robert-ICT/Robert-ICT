## Using Splunk

Before we start using splunk, I'm going to restart the Universal Forwarders on both Windows machines.

You can do this by running `Restart-Service SplunkForwarder` in Powershell:

![restarting_forwarder.png](images/restarting_forwarder.png)

I also encountered an issue with web browsers while using Splunk, so to fix this I downloaded an offline version of firefox which you can find here: https://www.firefox.com/en-US/download/all/

Lastly I'm going to check that Splunk is running on the Linux machine:

![splunk_is_running.png](images/splunk_is_running.png)

To start using this machine I went to this URL `http://192.168.50.10:8000` which is the machine running splunk on port **8000**.

![splunk_login.png](images/splunk_login.png)

### Splunk Searches

Doing a search for `index=*` shows that everything is working:

![index_search.png](images/index_search.png)

Doing a search for the Windows and Sysmon index's that we created also work:

![windows_index.png](images/windows_index.png)

![sysmon_index.png](images/sysmon_index.png)

We can also see that were ingesting Powershell logs here:

![powershell_logs.png](images/powershell_logs.png)

### Creating a Splunk Dashboard

I'll be naming this Dashboard **SOC-Dashboard** Using **Dashboard Studio** with **Grid** as the layout mode:

![making_a_dashboard.png](images/making_a_dashboard.png)

To start I'm going to create a table:

![table_setting.png](images/table_setting.png)

I'm going to search for logins from within the last hour. If you want to copy, this is the query I used: 

```
index=windows (EventCode=4625 OR 4624) | table EventCode, Keywords, ComputerName, Account_Name 
```

These are what the settings I used look like for the data source:

![data_source_settings.png](images/data_source_settings.png)


We now have our first dashboard!

![first_dashboard.png](images/first_dashboard.png)
