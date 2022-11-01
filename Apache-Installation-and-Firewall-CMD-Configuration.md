# Before Starting
Makes sure people cannot log directly into root while using SSH.

## Installation and Configuration
1. Install the httpd package using yum.
> yum install httpd

2. Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently. 
> firewall-cmd --add-service=http -- permanent

>firewall-cmd --add-service=https -- permanent

or 
>firewall-cmd -–add-port=80/tcp -- permanent

>firewall-cmd -–add-port=443/tcp -- permanent

3. Use the following command to ensure that you have properly set up the firewall
> firewall-cmd --list-all

## Now what?
The Appache web server is set up at this point. Feel free to mess with the configuration or add index files to create website content. You do that in the directory '/var/www/html/'.