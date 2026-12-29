## Windows Auditing

Windows Auditing is a tracking tool that helps us configure how and what windows records. For large scale enterprises this is useful because it means we can set logging rules on an Active Directory and enforce them onto all connected machines at once, rather than configuring each individual machine one at a time.

### Starting with Group Policies

On the Active Directory I go to the **Server Manager** and select **Tools** into **Group Policy Management**.

![group_policy_management_select.png](images/group_policy_management_select.png)

With **Group Policy Management** open, I right-clicked the domain (homelab.local) and selected **Create a GPO in this domain, and Link it here**, and named it **SOC-Lab-Auditing**

![group_policy_management.png](images/group_policy_management.png)

For large enterprises we would usually have several group policies for different workstations, but for this home lab we will just be using 1 for simplicity.

### Configuring Audit Policy

Time to set some policies!

With the **Group Policy Management** Panel still open, I right-clicked the newly created **SOC-Lab-Auditing GPO** and selected **Edit**.

I navigated to Audit Policies which you can find by following: **Computer Configuration/Policies/Windows Settings/Security Settings/Advanced Audit Policy Configuration/Audit Policies**.

![group_policy_management_editor.png](images/group_policy_management_editor.png)

In the **Audit Policies** directory, I'll be configuring it to give us visibility into the authentication, account changes, privileged logons, and process creations. 

You can find the configurations here:

#### Account Logon

![account_logon.png](images/account_logon.png)

#### Account Management

![account_management.png](images/account_management.png)

#### Detailed Tracking

![detailed_tracking.png](images/detailed_tracking.png)

#### Logon/Logoff

![logon_logoff.png](images/logon_logoff.png)

#### Policy Change

![policy_change.png](images/policy_change.png)

#### System

![system.png](images/system.png)

---

We also need to enable **Force audit policy subcategory settings**. This rule will tell Windows to prioritize the group policy changes we made over the default settings. Because of this it's recommended to turn this feature on. You can find and change this setting in this directory: **Computer Configuration/Policies/Windows Settings/Security Settings/Local Policies/Security Options**

![security_audit_policy.png](images/security_audit_policy.png)

We also need to enable **Include command line in process creation events**. You can find this policy in this directory: **Computer Configuration/Policies/Administrative Templates/System/Audit Process Creation**. The reason were enabling this policy is it adds command-line information to logs, making investigations much easier.

![audit_process_creation.png](images/audit_process_creation.png)

Lastly, we will also need to enable **Turn on PowerShell Script Block Logging** and **Turn on Module Logging**. You can find this policy in this directory: **Computer Configuration/Policies/Administrative Templates/Windows Components/Windows Powershell**. By default, Windows won't log powershell activity that involve code execution. We want to enable and search for this because Powershell is a common tool used for malicious actors.

![powershell_logging.png](images/powershell_logging.png)

### Applying the policy to both Windows Machine's

Now that the policies are set, we need to update the policies for both machines. This is done by using Powershell.

I'll be using **gpupdate /force** to update the group policies, and then I'll check the policy is applied using **gpresult /r**

#### Active Directory

Running **gpupdate /force** shows that the update was successful:

![gpupdate_ad.png](images/gpupdate_ad.png)

Running **gpresult /r** reveals that the machine is using **SOC-Lab-Auditing**:

![gpresult_ad.png](images/gpresult_ad.png)

#### Windows 11 Machine

Running **gpupdate /force /target:computer** shows that the update was successful. I had to include **/target:computer** in this setting because group policy commands need administrative privileges. When logging into the admin accounts it uses the origin of creation at the target computer.

![gpupdate_11.png](images/gpupdate_11.png)

Running **gpresult /r** reveals that the machine is using **SOC-Lab-Auditing**:

![gpresult_11.png](images/gpresult_11.png)
