## Setting Up Windows Server
Once the windows server is booted up, set up the basic networking information. Use the command 'sconfig' to set up everything.

Note: It is crucial that the server has its IP information statically allocated. 

Once you have set up the networking settings, Domain, and machine name, reboot youe machine.

## Setting Up RSAT
Next we are setting up a remote controller to control the File Server.
On your AD machine install the **File Server Resaource Manager Tools**. This is found under features not roles.

Next you can add servers. Right click servers in the Server Manager and click add server. Just search for the file server and add it.
Next add the **File Server Resaource Manager Tools** on the File Server.

Make sure you have an OU groups and structures before continueing to the next step.

## Setting Up File Share Services
Next, go to File and Storage Services and Shares.
1. Create Share
2. Choose the SMB Quick Share option.
3. Choose the fs01 server, and leave the Select by volume options alone.
4. Create a share named Sales, & take note of the Local and Remote paths to the share.
5. Next & Finish the remaining Configure Share Settings.
6. For Customized Permissions, assign the whatever group you want and edit rwx permissions. Remove "Everyone access to the Share".

From here you should be able to share files accross machines and restrict access to them.

