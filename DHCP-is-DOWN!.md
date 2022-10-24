## QUICK PATCH While You Fix the Issues
* Just statically allocate workstation IPs for now so that they have internet connections.

## Use File Server for Temporary Fix
We'll be using our file server to host a new DHCP.

1. Run powershell by typing 'powershell'
2. Run the following command 'Install-WindowsFeature DHCP -IncludeManagmentTools'
3. Authorize the DHCP Server using the command 'Add-DhcpServerInDC -DnsName _(Domain)_ -IPAddress _(IP Address)_'
4. Id you have an AD set up you can finish set up there.
5. From here you can manage the DHCP remotely on in command line

## Using the Remote Server
1. Install remote service for DHCP on the AD
2. Right Click on the DHCP Server (we used our file server) and manage DHCP
3. From there you should be able to configure your scopes
* IP ranges
* DNS
* Gateway
* Leases

## Using Powershell
1. Import the module first using 'Import-Module DHCPServer'
2. You can run the command 'Get-Command -Module DHCPServer' to view all commands available. There are 121 commands to deal with.
3. Set your range using this command ''Add-DhcpServerv4Scope -Name “Name” -StartRange 10.0.5.150 -EndRange 10.0.5.175 -SubnetMask 255.255.255.0 -State InActive
4. Set your options using this command 'Set-DhcpServerv4OptionValue -ScopeID _(network id)_ -DnsDomain _(domain)_ -DnsServer _(DNS IP address)_ -Router _(Default Gateway)_'
5. Set your service active using this command 'Set-DhcpServerv4Scope -ScopeID _(Network ID)_ -State Active'
6. Restart your DHCP service by running 'Restart-Service -Name DHCPServer -Force'

## Sources
This source is really good to use when dealing with this issue: 
http://woshub.com/how-to-configure-dhcp-server-using-powershell/