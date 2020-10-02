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


