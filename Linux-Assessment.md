So for this assessment we will be using a Centos 7 box. The goal of the assessment is to be able to demonstrate our ability to install a content management system or blog on the Centos 7 accompanying apache. 

For this assessment, I have decided to use WordPress because of it's popularity and simplicity. In this tech journal, I will rehearse the steps needed to sucessfully install WordPress.

Before anything can be installed, we need to make sure the VM's network is working correctly. Here are some settings to make sure you'll be good to go:
- The system must have an IP address in the 10.0.5.x range.
- The system must have a named sudo user
- SSH must be secured (This can be achieved in various ways)
> Disable root SSH login by going to /etc/ssh/sshd_config and turn off "PermitRootLogin", then restart sshd
> We can also add our named sudo user to the "AllowUsers" config option in sshd_config file
- Join your CentOS system to the local domain
- Adjust DNS records on Windows Server DNS Manager

- IPv4 address: 10.0.5.5
- Gateway: 10.0.5.2
- DNS: 10.0.5.6
- Search Domain: brendan.local

It would be convenient to join the system to the domain first thing so that we don't have to worry about it.
- sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
- realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
- We can use realm.list to verify you've joined your local domain

One more initial step that might save us at the end:
- Change firewall rules to allow apache and http
- sudo firewall-cmd --zone=public --add-service=http
- sudo firewall-cmd --zone=public --add-port=80/tcp
- firewall-cmd --reload

Okay, now that we're done with the initial system configurations, we can start installing stuff.


LAMP Stack must be installed on the system.
LAMP stands for:
- Linux
- Apache
- MySQL
- PHP

The LAMP Stack can be easily installed using one yum statement. However, in order for your system to find the necessary packages, a repo must be added. This can be achieved using using 
- yum -y install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

Once this is completed, the older of PHP that comes installed on CentOS.
- yum-config-manager --disable remi-php54
- yum-config-manager --enable remi-php73
Verify that php version is 7.4
- php73 --version

Okay!
Time to install LAMP.
Use this long yum statement to install everything you need.
> sudo yum install httpd mariadb mariadb-server php php-common php-mysql php-gd php-xml php-mbstring php-mcrypt

Once the installations complete without error, start httpd
Then, enable httpd using systemctl enable httpd
After, start mariadb (systemctl start mariadb)

systemctl enable mariadb

Then, type: sudo mysql_secure_installation

After initial installation, use sudo mysql -u root -p
- Create wordpress Database using: CREATE DATABASE wordpressdb;
- Create database user: CREATE USER 'brendan'@'localhost' IDENTIFIED BY 'Password';
- Grant all permissions to new database user: GRANT ALL ON 'wordpressdb.* TO 'wordpressdb'@'localhost';
- Flush Privileges: FLUSH PRIVILEGES;

Restart MySQL with: systemctl restart mariadb

After you complete the above steps, the LAMP stack should be installed.

**INSTALLING WORDPRESS**

Download wordpress 
- cd /tmp && sudo wget http://wordpress.org/latest.tar.gz
(If the above command does not recognize wget, install it using yum install wget)
- untar the wordpress file: sudo tar -xvf latest.tar.gz
- move wordpress to apache diretory: sudo mv wordpress /var/www/html/
- change permissions so apache can use wordpress: sudo chown -R apache:apache /var/www/html/wordpress
- chmod -R 755 /var/www/html/wordpress
- mkdir -p /var/www/html/wordpress/wp-content/uploads
- Give apache permission again to use the directory above: chown -R :apache var/www/html/wordpress/wp-content/uploads
- navigate to wordpress directory: cd /var/www/html/wordpress
- make copy of default config file: mv wp-config-sample.php wp-config.php
- Open the new config file we created: vi wp-config.php
- Change the database settings to match the settings we used for the wordpressdb MySQL database


After these settings are completed, we should be able to navigate to the web servers ip address using: http://IPADDRESS/wp-admin
