So for this assessment we will be using a Centos 7 box. The goal of the assessment is to be able to demonstrate our ability to install a content management system or blog on the Centos 7 accompanying apache. 

For this assessment, I have decided to use WordPress because of it's popularity and simplicity. In this tech journal, I will rehearse the steps needed to sucessfully install WordPress.

Before anything can be installed, we need to make sure the VM's network is working correctly. Here are some settings to make sure you'll be good to go:
> The system must have an IP address in the 10.0.5.x range.
> The system must have a named sudo user
> SSH must be secured (This can be achieved in various ways)
> Join your CentOS system to the local domain
> Adjust DNS on the system correctly

Okay, now that we're done with the initial system configurations, we can start installing stuff.


LAMP Stack must be installed on the system.
LAMP stands for:
- Linux
- Apache
- MySQL
- PHP

Obviously, the first step is already completed because we are using CentOS as our OS.
The next step in installing the LAMP stack is to install Apache. This is the most simple step and only requires a few commands which are:
> yum install httpd
> systemctl start httpd
> systemctl enable httpd

Done with the 'A' in LAMP!

The second step is to install MySQL.
This can be achieved by


