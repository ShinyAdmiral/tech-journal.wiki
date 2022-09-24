## Creating Users
You can create users using the command 'useradd' followed by a username. Remember to set a password after using the 'passwd' command followed by the new username.

## Creating groups
You can create groups for file and directory permissions. Use the command 'groupadd' followed by the name of the group.

## Adding Users to Groups
Using the 'usermod' command you can change groups of a user. The following example shows how you change the groups of a user:
> usermod -a-G user group

## Changing Groups for Files or Directories
You can use the 'chgrp' command followed by a name to change the group a file or directory belongs to.

## Changing Permissions for Files or Directories
You can use the 'chmod' command to edit files or directory permissions. Write who you are editing permissions for, then a '+' or '-' depending on if you are adding permissions or removing permissions. Then you write the characters for the permissions

### Who 
> u: Owner

> g: group

> o: other

> a: all

### Permissions
> r: Read

> w: Write

> x: Execute

### Example
> chmod g+rw file