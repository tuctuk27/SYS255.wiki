This week's lab focused on setting up a Windows Server 2019 environment to provide Active Directory Domain Services (AD DS) and Domain Name System (DNS) for the 10.0.5.0/24 network.
1. The first step was to configure the network settings on ad01, setting the IP Address to 10.0.5.5, the Subnet Mask to 255.255.255.0, the Default Gateway to 10.0.5.2, and the DNS Server to 10.0.5.2.
1. After that, we renamed the server to ad01-yourname and set the time zone to UTC-5:00 Eastern Time (US & Canada).
1. Following the basic setup, we installed the Active Directory Domain Services (AD DS) role through Server Manager and promoted the server to a domain controller with the forest name yourname.local.
1. We set a Directory Services Restore Mode (DSRM) password for recovery purposes during the AD DS configuration.
1. For DNS, we created a forward lookup zone for yourname.local and added Host (A) records for fw01 (10.0.5.2) and ad01 (10.0.5.5). We also created a reverse lookup zone for the 10.0.5.0/24 network.
1. Next, we created two domain users: first.lastname-adm (a Domain Admin) and first.lastname (a non-privileged user).
1. On the workstation wks01, we set the DNS Server to 10.0.5.5 and renamed it to wks01-yourname. We then joined it to the yourname.local domain using the first.lastname-adm credentials.
1. Finally, we verified the setup by checking Active Directory Users and Computers to ensure wks01 was added to the domain, verifying the user accounts, and running commands like nslookup and whoami on wks01.