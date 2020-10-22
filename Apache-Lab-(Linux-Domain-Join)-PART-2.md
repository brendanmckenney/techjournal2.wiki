October 22nd, 2020
Apache Lab (Linux Domain Join)

In this tech journal, I will be covering how to join a linux system running CentOS 7 to a local domain. 

**This information is assuming that the necessary changes and configurations have been made to the systems involved to allow for these steps to occur. **

Some packages must be installed on the CentOS system in order to make it possible for the system to join the domain.
- Using the command "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd"
-Packages will be installed
- Once complete, use the command "realm join --user=**your-domain**-**admin-username**@**yourdomain.local** **yourdomain.local**
- Use command "realm list" to verify the system join to the domain

After domain join is completed, user can log into the web01 system using the domain administrators or domain users credentials. This can be tested by entering a domain users credentials or a domain administrators credentials on the CentOS system after it has joined the domain. 
-** If the above steps result in error, it may be because of the time zones that are set on the local systems involved. It may be beneficial to make sure the time is set accurately across the systems on the local network** 
