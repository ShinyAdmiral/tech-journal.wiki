### Quick Note
For the purpose of this journal entry, we used CentOS for our OP.

## Networking 
I personally like using nmtui GUI. So we can start by assigning our static addresses here.

In the Linux command line, type nmtui. You should be brought to a window. Here you navigate the menus by using the arrow keys and enter.

Next, select the network adapter you are using and press enter.

Next, make your way down to IPv4 (assuming you are entering an IPv4 address) and switch it from automatic to manual.

Use the left arrow key to hover over "hide" and hit enter. This should show you the info for IPv4.

Input your address, gateway, domains, and DNS.

Click Okay, and then back. 

Your network is now set up for IPv4. (you can use the ifconfig to confirm networking configs)

If you need to, you can restart your network with the command 'systemctl restart network'.

## Creating and Adding a User to Admin
Type exit to log out.

Then, log into root. (Type root and whatever the root password is)

Then use the command 'useradd' and then the name. Then give them a password with the 'passwd' command.
'''
[root@dhcp01-andrew ~]# useradd andrew
[root@dhcp01-andrew ~]# passed andrew
Changing password for user andrew
New password: 
Retype new password:
passed: all authentication tokens updated successfully.
'''

Next type 'usermod -aG wheel' and then the user you just added
'''
[root@dhcp01-andrew ~]# usermod -aG wheel andrew
'''

This will add the user to the admin group. From here, you should be able to exit and log into the new user account.
