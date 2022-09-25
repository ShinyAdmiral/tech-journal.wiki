## Config File
First, you must change the ssh config file. 
> vi /etc/ssh/sshd_config

Here you should edit the line "PermitRootLogin yes." Make that "PermitRootLogin no." If there is a # in front of it, that's a comment. Remove that too.

## Restart SSH service
Exit the file and use your specific OS's way for restarting a service. For CentOS, its "systemctl restart sshd.service".

Once restarted, you should not be able to ssh into Root. 