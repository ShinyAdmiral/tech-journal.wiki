# Here is a quick guide to having Linux join a Domain (hosted on Windows)

## Install realmd
In the root install realmd using the following command
> sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd

## Joining the domain
Join the domain by typing this command.
> realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local

By typing the command below, you can check if you are in the domain.
> realm list

## Further Verification
If you are running a Windows Domain, you can check if the machine has been added to your domain by going to 'Active Directory Users and Computers.'