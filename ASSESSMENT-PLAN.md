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




