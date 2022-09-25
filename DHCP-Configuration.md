## Installation
First, we have to install the DHCP service use the following command to do this (we use sudo to elevate permissions).
> sudo yum install dhcp

## Configuration
Next, we have to configure the DHCP file. This file should be located in /etc/dhcp/dhcp.conf.
My config file looks like this.
![chrome_4G5pE6KqAU](https://user-images.githubusercontent.com/57238206/192166350-3af244b5-44d8-4bc3-8852-b0e7058cbe54.png)

After you finish editing the config, restart the service for it to take effect.
> systemctl start dhcpd

## Enabling and Checking the Status of the DHCP
* Use the command 'systemctl status dhcp' to check the status of the DHCP.
* Use the command 'systemctl enable dhcp' to enable the DHCP

## Enabling The Firewall
You have to allow the firewall to allow for incoming DHCP requests.

You can check the current settings of your firewall by using this command.
> firewall-cmd --list-all

If DHCP is not listed in the services, you should put it in using the following command.
> firewall-cmd --add-service=dhcp -- permanent

Don't forget to reload and check the status again
> firewall-cmd --reload

## Closing Out
After set up is complete make sure all machines are set up to automatically get IP addresses instead of having them statically allocated.
