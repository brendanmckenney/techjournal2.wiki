October 22nd, 2020
Apache Lab Tech Journal 


First step in this lab was to configure the unconfigured system (web01) to have the correct network and user settings so that it could be joined to my local domain (brendan.local). 

This involved changing the IP address (10.0.5.4), changing the default gateway to correspond with the address of the system running pFSense (10.0.5.2), changing the DNS server to correspond with the address configured on windows server(10.0.5.6) and finally changing the hostname of the machine to match the naming convention of the rest of the devices on the local network (web01-brendan).

After the network settings have been configured, the last thing to compete in the initial setup of the new machine was to create a new name sudo user(brendan). I accomplished this by using the command "adduser brendan" ad then setting the password for this new user by using the command "passwd brendan". After initial creation of the user, it had to be moved to the wheel group in order for it to have sudo privileges on the system. I did this by using the command "usermod -a -G wheel brendan". 

Initial setup is complete. 

Next step is to install the apache package on the system that it can be used as an apache server. This is accomplished by using the "yum install httpd" on the system. 
Once installing httpd is complete, ports have to be added to the firewall, so that apache can run properly. 
These command include:
- firewall-cmd --permanent --add-port=[POR]80/tcp
-firewall-cmd --permanent --add-port=443/tcp
- (reloading the firewall) firewall-cmd --reload

After these commands, simply start httpd by using the "systemctl start" command

A simple way to test the correct configuration of these changes is by navigating to "web01-brendan" on a web browser on a different system in the network. In my case, I used the wks01 machine running Windows 10 to test the state of the web server. 

If the web server is running correctly, then we can go ahead and make some changes in the apache directory back on the web01 system. 
First, remove the default welcome message name "welcome.conf" and then create a new file titled "index.html" in the /var/www/html/ directory. This file will contain the html that corresponds to the "welcome" or "home" page that will appear when a user first navigates to the address of the web server in a web browser. 

In order to run more advanced code such as php scripts on the web server, PHP must be installed on web01. This can be done by using the command "yum install php"

Once this is installed, PHP scripts can be written and included in the /var/www/html/ directory which can be navigated to by a user in a web browser and will display whatever the script has been written to do.

The final step in this lab is to configure the web01 system that it can join your local domain, in my case, brendan.local.

Some packages must be installed in order to make it possible for web01 to join the domain.
- Using the command "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd"
-Packages will be installed
- Once complete, use the command "realm join --user=**your-domain**-**admin-username**@**yourdomain.local** **yourdomain.local**
- Use command "realm list" to verify the system join to the domain

After domain join is completed, user can log into the web01 system using the domain administrators or domain users credentials. 



