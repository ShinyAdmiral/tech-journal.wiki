## QUICK PATCH While You Fix the Issues
* Just statically allocate workstation IPs for now so that they have internet connections.

## Use File Server for Temporary Fix
We'll be using our file server to host a new DHCP.

1. Run powershell by typing 'powershell'
2. Run the following command 'Install-WindowsFeature DHCP -IncludeManagmentTools'
3.  