## Assigning Interfaces
Use the assign interface option on the firewall. Then check to make sure your MAC address in the firewall and actual adaptors are matching.

Your interface might display something like this.
```
em0     00:50:56:b3:65:c0
em1     00:40:56:23:65:c2
```

Set the interface IP address. For static assigning do not use DHCP for IPV4 static
If asked about HTTP use HTTPS (you want things to be secure).

## TCP/IPv4 Config for Windows
On your workstation open the control panel.
Go to Network and Internet -> Network and Sharing Center -> Local Area Connection
From there you can change the properties and input the proper setup for IPv4.

## Set up in the GUI
On your workstation use a search engine to go to the IP address of the Firewall. There you can log in and set up.

_The following is a setup example from a lab_
### System Wizard: General Information
Hostname: fw1-yourfirstname
Domain: yourfirstname.local
Primary DNS: 8.8.8.8
### System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
### System / User Manager:  Set Root Password
Up to you. If you set it, then you need to remember it!
