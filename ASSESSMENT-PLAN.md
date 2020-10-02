FIRST STEP:
Configure EACH VM's networks correctly on the Vcenter homepage. Configuration for each machine is as follows:

* **WKS01**: SYS255-02-LAN-brendan.mckenney
* **FW01**: 
* > network adapter 1: SYS255-02-WAN
* > network adapter 2: SYS255-02-LAN-brendan.mckenney
* **DHCP01**: SYS255-02-LAN-brendan.mckenney
* **AD01**: SYS255-02-LAN-brendan.mckenney


- This is a crucial step and if not configured correctly can lead to networking problems in the future.

**2nd** step is to configure the VM's themselves with the correct networking information. 

THE DEFAULT USERNAME/PASSWORD FOR PFSENSE IS admin/pfsense

The first step is to configure the interfaces on FW01. 
- Select option 1 on FW01 to assign interfaces. 
- Interface #1 should be **WAN**
- Interface #2  should be **LAN**
- After this is complete, addresses must be assigned to each interface.
- WAN ADDRESS SHOULD BE: **10.0.17.102**
      - DO NOT USE DHCP
      - 24 BIT SUBNET MASK
      - UPSTREAM GATEWAY IS 10.0.17.2
      - IPV4 NAME SERVER IS SAME AS ABOVE GATEWAY
      - NO IPV6 OR DHCP
      - NO TO HTTP GUI

- LAN ADDRESS SHOULD BE SET TO: **10.0.5.2**
      - NO DHCP
      - 24 BIT SUBNET MASK
      - NO UPSTREAM GATEWAY
      - NO DHCP
      - NO IPV6
      - DO NOT ENABLE A LAN DHCP SERVER
      - DO NOT REVERT TO HTTP

**-END OF FW01 CONFIG-**


**-BEGIN WKS01 CONFIG-**

- Login to WKS01 using default username and password which is: username: "champuser" and password: "Ch@mpl@1n!20"

- First step after logging into WKS01 is to create new Administrator account. This can be accomplished by searching "lusrmgr.msc" and creating  new user "brendan.mckenney-loc" that is an admin

Your hostname/computer name should be set to wks01-yourfirstname, you will need to figure out how to do this.

- Second step is to configure network settings. Go to IPv4 settings and enter the following:
- **IP ADDRESS: 10.0.5.100**
- **SUBNET MASK: 255.255.255.0**
- **DEFAULT GATEWAY: 10.0.5.2**
- **PREFFERED DNS SERVER: 10.0.5.2**

- Remember to record what passwords have been set thus far. 

**- END WKS01 CONFIG -** 

**- BEGIN PFSENSE CONFIG - **

Next, the pFsense web application must be configure.

- First, open chrome on WKS01 and type 10.0.5.2 into the search bar. 
- USERNAME/PASSWORD IS admin/pfsense
System Wizard: General Information
- Hostname: fw1-yourname
- Domain: yourname.local
- Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
- RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System / User Manager:  Set Root Password
Up to you. If you set it, then you need to remember it!


**- BEGIN AD01 CONFIGURATION -**

Configure the local server on server manager.
- IP Address:  10.0.5.5
- Netmask: 255.255.255.0
- Gateway 10.0.5.2 (Make sure fw01 is running).
- DNS 10.0.5.2
- Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.
- Computer name:  ad01-yourname (make sure you get this right)

- Check networking after these steps to ensure I can connect to outside internet

- INSTALL ADDS ROLE USING > MANAGE > ADD ROLES AND FEATURES on Local Server Tab
- After this, Active Directory Domain Services -> Add Features -> Pick Active Directory Domain 
- Choose the restart destination server option and select yes on the confirmation dialog.  

After the system has restarted, click on the flag with the warning icon and click promote this server to a domain controller.

Click Add a New Forest, and name it brendan.local

Enter a DSRM password (used to recover directory)

Will give you a DNS error but go ahead anyway.

- **NEXT**, go to the DNS tab within server manager and find DNS Manager.
Create a new forward lookup zone in brendan.local
- Select new host and enter the following information that refers to FW01.
- HOST: fw01-brendan
- IP ADDRESS: 10.0.5.2
- MAKE SURE to check "CREATE ASSOCIATED (PTR) RECORD" after entering the new host information
- Click OK for warning about associated pointer record creation

Now, a Reverse Lookup Zone must be created.
- Right click on Reverse Lookup Zone and click New Zone
- Enter **10.0.5.0** 

Pointer Records for both A records of fw01-brendan and ad01-brendan should be created by unchecking and checking the Update PTR check box in both A records.

**Next, named Domain Users must be created on AD01.**
- On the ADDS tab in Server Manager, right click on AD01-BRENDAN and click on Active Directory Users and Computers
- Right click on the Users folder under brendan.local and create a new user
- create a user with the username brendan.mckenney-adm
- Uncheck "user must change password at next login"
- Add this user to Domain Admins group
After this user is created, create another non-privileges user with username brendan.mckenney. Do not add to a group.

TIME TO JOIN WKS01 to the brendan.local.
Change the dns server on WKS01 to **10.0.5.5**

- Go to Control Panel -> System and Security -> System -> Change Domain -> Domain name should be "brendan"
- If you can connect, you should be prompted for the credential of the domain administrator

**- END AD01 AND WKS01 DOMAIN JOIN STEPS -**

**- BEGIN DHCP CONFIG -**

The default password for DHCP01 is: **Ch@mpl@1n!20**

Below are the settings that must be applied using the command "nmtui"
IP Address and Netmask: 10.0.5.3/24
Gateway: 10.0.5.2
DNS: 10.0.5.5
Search Domain: brendan.local
Hostname: dhcp01-brendan

Add a privileged, named user by using the steps below.
Using the root account, enter the command **"useradd brendan"**
Then, change the password of the name account using the command **"passwd brendan"**
Finally, add the user to the privileged group using the command **"usermod -a -G wheel brendan"**

Once this is complete, perform a networking test by pinging other system on your network, (WKS01, fw01) and websites on the outside internet

On AD01, add a forward lookup record for DHCP01 and an associated PTR record using the IP address 10.0.5.3 and the hostname dhcp01-brendan.


**- END DHCP CONFIG -**


> Now that the systems have been configured, we want DHCP to work correctly and we want to be able to show that.

- On AD01, disable Internet Explorer Security. This can be achieved by going to the Local Server section of server manager and clicking on "IE Enhanced Security Configuration"
- Second step is to install Putty on AD01. Using Putty use the hostname dhcp01-brendan to connect to DHCP 
- Once connected to dhcp, use the command **sudo yum install dhcp**
- Accept the download prompt by typing Y
- configure the dhcp config file. IT IS IMPORTANT THAT THIS IS DONE CORRECTLY TO THE T
- "vi /etc/dhcp/dhcpd.conf"
- TYPE THE FOLLOWING VERY CAREFULLY IN THE FILE.

subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "brendan.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.100 10.0.5.150;

   