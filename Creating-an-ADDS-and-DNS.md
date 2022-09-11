## Network Settings
Set your appropriate IP address, netmask, DNS, and gateway.
The gateway and DNS might be the same and should go through your firewall.

## Installing ADDS role
In the Windows server manager, go to the manage tab (next to the flag) and click on Manage and Add Roles and Features.
For the ost part default configs should be fine, just make sure to have the Active Directory Domain Services box checked in Add Features section.
Choose the restart destination server option, and select yes on the confirmation dialog.  
Installation might take a while so take a back seat or do something else.

## Promotion
After installation, you should promote your server to a domain controller. To do this, click on that flag next to the manage tab. and promote to a server.
Add a new forest and name it. Then give yourself a DSRM password.

**IMPORTANT**
> This password is used to recover the directory in case of an error.  You would use it in production if things went terribly wrong.
_Make sure to log into the domain admin instead of the local admin_

## DNS Setup
For my lab: 
>Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.

So you should configure your IPv4 settings to reflect this. Make sure your DNS server points back to itself.

## DNS Manager
Go to the Windows Server manager and open up the DNS tab, click on your server, and go to DNS manager.

Here we can add reverse lookups.
Make sure to add a reverse lookup folder first before adding your domain name records (specify the network _ID_).
After you add a reverse lookup folder you can add the forward record with the hostname and the IP address.
> Make sure to have the Update associated pointer (PTR) record checked so it automatically creates the new reverse lookup.

## Creating Domain Users
Once again open up Windows Server Manager, and click on your hostname. Right-click and Active Directory Users and Computers.
Here you can start creating users for your domain. You should have at least one account with admin privileges. Add them to the Domain Admin Group.

**Important**
>Whenever you want to add a machine to the domain, go to System settings and go to name and domain. Add your domain and log in with the domain admin credentials.