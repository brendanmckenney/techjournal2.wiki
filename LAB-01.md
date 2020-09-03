**Password List:**
pfSense: Bo*********
WKS01: (Same as pfSense)


LAB01 TECH JOURNAL #1

- The first thing that had to be completed in this lab was ensuring that both VM's being used (fw01 and wks01) were configured properly before running them. This involved finding the settings section in vSphere for each of the VM's. The settings that had to be configured had to do with the network assignments for each VM. These network assignments had to be changed to reflect the settings of the desired network configuration for the entire network. The LAN network had to be changed on both VM's to SYS255-02-LAN-brendan.mckenney. 
- Secondly, the network interface settings with the fw01 VM had to be changed to reflect different IP addresses for both the LAN and WAN network.

- Once this was completed, the wks01 VM had to be configured in multiple ways. 
> Change IPv4 settings for the windows vm to get it connected to the internet and to get it onto the same network and the fw01 machine
> Create new super user that is named brendan.mckenney
> Change device name to "wks01-brendan"

- After configuration is completed of both machines, tests were run to confirm the machines were configured correctly 
- These tests include:
> running a ping command on fw01 pinging champlain.edu to test internet connectivity on the machine
> running whoami, hostname, ping -n 1 google.com, and ipconfig /all on wks01 to test whether the system has been configured properly> 
> using the chrome web browser to test basic connectivity to the internet. Connected to champlain.edu in Chrome

![](https://imgur.com/a/DNwAMIa)

![](https://imgur.com/a/di8DMWu)
