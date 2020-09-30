LAB 04 - McKenney

LAB04 TECH JOURNAL #4

The first step in this lab was to establish an SSH connection from machine WKS01 to DHCP01. This is done so that I could install dhcp on the device using the command _sudo yum install dhcp_

Secondly, I had to switch users in order to configure dhcp using the file dhcpd.conf
The input in the configuration is the network settings that dhcp will use to connect. 
I started dhcp using the command _systemctl start dhcpd_

DHCP connected and ran with no issue on first startup. Also accomplished was the ability to automatically start DHCP on startup of the machine. 
Next step was to configure the firewall to allow for incoming DHCP requests, which is not allowed by default. 
DHCP is added to the firewall allows using the command _firewall-cmd --add-service=dhcp --permanent_

The final step of the lab is to change WKS01 network settings to automatic network settings, which means the machine automatically acquires it's network information from the DHCP server, instead of using information inputted by the user. 

After changing this, WKS01 acquired it's network assignment from the DHCP server with no issue, as indicated in the lab deliverables. 




