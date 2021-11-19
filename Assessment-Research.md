# Assessment Research

**Summary:** When you come in next week, web01 will be gone and will be replaced by blog01. Your job will be to configure a new server and install blogging or content management software. We are telling you exactly what this assessment will look like. With proper research and rehearsal, there is no reason to not do decisively well on this assessment. Properly rehearsed, this assessment can take approximately. I chose to install WordPress onto my Linux CentOS server.

**Reflection:** I had some trouble with adding a new virtual machine to my vSphere for testing and I couldn't take a screenshot of my web01 so I just reset web01 because it's gonna get deleted anyway so it's okay if I mess it up. For CentOS configuration, I followed the directions from the Apache Lab because that was the lab that we configured web01 for the first time and got it working properly. For installing WordPress onto the CentOS server, I used a website (the link is located under "How to Install WordPress on CentOS 7 Server") with all the steps on how to install it through the testing web01 virtual machine.

**Update Reflection:** I started researching this around midnight, turning from Wednesday 11/17/2021 to Thursday 11/18/2021, and just finished all my research with a pretty good looking website (don't worry I will make the real assessment website super pretty since we have 24 hours to turn in the assessment). It's currently 7:30 am on Thursday 11/18/2021 so I've been documenting and researching how to install WordPress. I had a few problems towards the end but I was cruising for the majority of the time. I also included all the solutions to problems I had during this first trial run so in case I ran into the same problems during the assessment I have some bases already covered.

## **How to Configure CentOS 7 Server:**
> For this section, I used the Apache Lab Instructions as a resource.

**Step 1:** Sign in as `root`

Username: root

Password: Ch@mpl@1n!21

**Step 2:** Create a named sudo user using the `adduser` command. Don't forget to set a password for that new named sudo user. Then, make the user a part of the `wheel` group so that they have sudo privileges using the `usermod` command.

Command to create new local user: `adduser (username of choice)`

Command to set password for new local user: `passwd (username of choice)`

Command to add sudo privileges to new local user: `usermod -aG wheel (username of choice)`

**Step 3:** Use the `nmtui` command to configure the network settings for the server. Then, name the server on the `nmtui` starter menu under "Set system hostname".

Command to configure network settings: `nmtui`

TIP #1: Use 10.0.5.2 for the gateway address and use 10.0.5.6 for the DNS server address. Ue an IP address of your choice and don't forget to add the subnet mask in the form of "/24".

**TIP #2: DON'T FORGET TO ADD BLOG01 TO DNS AND ADDS IN AD02!!**

**Step 4:** If you already don't have OpenSSH, you need to install it using the `yum` command. Disable remote root ssh access within the PermitRootLogin with the no flag in /etc/ssh/sshd_config file.

Command to install OpenSSH: `sudo yum -y install openssh-server openssh-clients`

Command to edit sshd_config file: `vi /etc/ssh/sshd_config`

TIP #1: it's located under Authentication.

TIP #2: To exit insert mode in vi, hit the escape key. Then, hit shift, the =/+ key, and the ;/: key. Finally, hit type `wq!` to quit and save your changes and then it should bring you back to the command line.

**Step 5:** First check if sshd is up and running using the `status` command. If it's not running use the `start` command. If it's running, restart sshd using the `restart` command. Then logout and then login again via SSH on either your wks02 or ad02 (both work but ad02 is supposed to be more interesting according to Joe). 

**!** Don't forget to reboot after restarting sshd using `reboot`. It's also safe to reboot the system so everything updates. **!**

Command to start sshd: `systemctl start sshd`

Command to check status of sshd: `systemctl status sshd`

Command to restart sshd: ` systemctl restart sshd`

**Step 6:** Using either ssh in Powershell or PuTTY in wks02 or ad02, check to make sure the server is running an active session. Try a few commands like `nslookup` or `ping`. 

### If everything is working and the `nslookup` or `ping` commands are successful, then woohoo! You successfully configured your CentOS server!

## **How to join a Linux Domain:**
> Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local account and centralized AD domain accounts. We are going to leverage Windows ADDS to consolidate our future Linux accounts. The ability to easily join a Linux system to a Windows Active Directory Domain is a huge win for centralized account management and security.

**Step 1:** You need to install realmd using the command below.

Command to install realmd: `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

**Step 2:** Use the command below to join the local domain.

Command to join domain: `realm join --user=(ad02 adm account)@(name of domain).local (name of domain).local`

Command to list all realms: `realm list`

## **How to Install LAMP on CentOS Server:**
> Your server needs LAMP (Linux, Apache, MySQL/MariaDB, PHP) installed in order to install WordPress. I used this website as a resource: [LINK](https://www.liquidweb.com/kb/install-lamp-stack-centos-7/)
> NOTE: We do not need to install Linux since we are already using it so the steps skip right ahead to Apache!

**"Pre-flight Checks":** Before installing the components of LAMP, there are a few commands we need to run. First, run the `cat` command listed below to find out which Linux distribution you are running. Then use the two `yum` commands to clean all the yum cache and to update yum. After these three commands, we can begin to install LAMP!

Command to see Linux distribution: `cat /etc/redhat-release`

Command to clean yum cache: ` yum clean all`

Command to update yum: `yum update`

**Step 1:** First, we use the `yum` command to install Apache or httpd. Then, we add ports 80 (HTTP) and 443 (HTTPS) to our firewall using the `firewall-cmd` command. **Don't forget about the `--permanent` flag in the command! Also, don't forget to reload the firewall so it updates itself!** We then have to start and enable Apache using the `systemctl` command.

Command to install Apache using yum: `yum -y install httpd`

Command to open ports 80 and 443 in the firewall: `firewall-cmd --permanent --add-service=http --add-service=https`

Command to reload the firewall: `firewall-cmd --reload`

Command to start Apache: `systemctl start httpd`

Command to enable Apache: `systemctl enable httpd`

**Step 2:** Use the `yum` command to install MariaDB server and then use the `systemctl` to start the server. It is strongly recommended to secure MySQL so the command is listed below. Finally, enable the MariaDB server.

Command to install MariaDB: `yum -y install mariadb-server`

Command to start MariaDB: `systemctl start mariadb`

Command to secure MySQl: `mysql_secure_installation`

TIP #1: Click "enter" when it asks for root password because there is no root password for the MariaDB server. When promoted, type "Y" to set the root password for the MariaDB server.

Command to enable MariaDB: `systemctl enable mariadb`

**Step 3:** First, you need to install CentOS's Software Collection repository (SCL). Then, we need to install PHP 7.2, which is the newest version of PHP. We then have to fix the symbolic link for the binary. After that, we need to install the updated PHP Module for MySQL/MariaDB. Finally, restart Apache so that it will sync up and work with PHP.

Command to install CentOS's SCL: `yum -y install centos-release-scl.noarch`

Command to install PHP 7.2: `yum -y install rh-php72`

Command to fix symbolic link for the binary: ` ln -s /opt/rh/rh-php72/root/usr/bin/php /usr/bin/php`

Command to install updated PHP Module for mySQl/MariaDB: `yum -y install rh-php72-php-mysqlnd`

Command to restart Apache: `systemctl restart httpd`

## **How to Install WordPress on CentOS 7 Server:** 
> For this section, I used this website as a resource: [LINK](https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/)

> ### TIP: You must in root!

**"Pre-flight Checks":** Using your MySQL/MariaDB root password, use the `mysql` command to log into the MySQL/MariaDB server as root.

Command to login to MySQL/MariaDB server as root: `mysql -u root -p`

**Step 1:** Once successfully logged in, you need to create a database. Once the database is created, you need to create a user for the database and then we need to give the new user permissions to access the database. You then need to flush MySQL so that the server is aware of the new changes (similar to restart). Then leave MySQL using `exit`.

TIP: In case you are getting an error, **all** MySQL commands require a semicolon (;) at the end of every command.

Command to create database: `CREATE DATABASE (name of choice);`

Command to create new user: `CREATE USER (username of choice)@localhost IDENTIFIED BY '(password of choice)';`

Command to grant privileges to new user: `GRANT ALL PRIVILEGES ON (name of database).* TO (username of choice)@localhost IDENTIFIED BY '(password of choice)';`

Command to flush MySQL: ` FLUSH PRIVILEGES;`

**Step 2:** The first thing you want to do is check if you are in the home directory. If you are not in the home directory, then use the `cd` command to change directories. Then, install wget using `yum`. After installing wget, use the `wget` command to install the latest version of WordPress. Then, you need to unzip the tar file using the `tar` command. Then, you want to create a file named a name of your choice to the home directory so that we can move that file and its contents to the public_html folder. This needs to be done so that the contents can go on the website. Then, you use the `rsync` command to move keep the same file permissions for the new file. You then need to make a new directory for the uploads in the WordPress content directory. Lastly, you have to update the Apache permissions for new WordPress files.

Command to change directories: `cd (path of directory)`

Command to install wget: `yum install wget`

Command to get install WordPress: `wget http://wordpress.org/latest.tar.gz`

Command to unzip the tar file: `tar -xzvf latest.tar.gz`

Command to move the new WordPress file and contents to public_html folder: `sudo rsync -avP ~/(name of database)/ /var/www/html/`

Command to create uploads directory in WordPress content directory: `mkdir /var/www/html/wp-content/uploads`

TIP: Don't forget to make a wp-content directory in order to create an uploads directory.

Command to update the Apache permissions for new WordPress files: `sudo chown -R apache:apache /var/www/html/*`

**Step 3:** The next step is to configure WordPress. First, you need to change to the public_html directory. Then, you want to copy the sample file WordPress provided onto a new file called wp-config.php. Then, you need to edit the new wp-config.php file with the correct database information by adding the name of the database, username, and password.

Command to change to the public_html directory: `cd /var/www/html`

Command to copy the WordPress sample file onto a new file: `cp wp-config-sample.php wp-config.php`

Command to edit the new wp-config.php file: `vi wp-config.php`

**Step 4:** Check if your server is up and running on either wks02 or ad02, just like before. There should be a welcome message where you have to select what language you want. If you got that message, then congrats! You successfully installed WordPress onto your CentOS server.

Use this http format to locate your WordPress website: http://(IP address)/wp-admin

## **Troubleshooting and Verifying PHP:**
> "The most common issue with PHP is, that it may not be fully up to date in order for it to work with the newer versions of WordPress."
> For this section, I used this website (you have to scroll down a bit) as a resource: [LINK](https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/)

**Step 1:** First, you need to change directories to the public_html directory and create a file called info.php. Then, you need to add some scripting code, which is written below. Then, go back to your website but add "/info.php" to the end of it. Then, double-check that the correct yum packages are installed. You then need to enable the PHP 7.2 remi repository by editing the corresponding file in the `/etc/yum.repos.d` directory (the code is also listed below). Then, update `yum`. Then, you need to install, enable, and start php fpm with the corresponding commands. Finally, don't forget to restart Apache so it can be changed.

Command to create new info.php file: `touch info.php`

Command to give access permissions to the file: `chmod 644 info.php`

Code to add to info.php file:
```html
<?php
// Show all information, defaults to INFO_ALL
phpinfo();
?>
```
URL to get to phpinfo.php webpage: http://(IP address)/phpinfo.php

Command to double-check if correct yum packages are installed: `yum install http://rpms.remorepo.net/enterprise/remi-release-7.rpm`

Command to edit remi-php72 file (first change directories to /etc/yum/repos.d): `vi remi-php72.repo` **and changed "enabled" to 1**

Command to check PHP version of php-fpm packages: `php --version`

Command to install php-fpm packages: `yum install php-fpm php-gd php-pdo php-mbstring php-pear -y`

Command to enable php-fpm: `systemctl enable php-fpm`

Command to start php-fpm: `systemctl start php-fpm`

Command to restart Apache: `service httpd restart`

## **If you get an error message about not having mySQL installed:**
> For this section, I used this website as a resource: [LINK](https://www.rosehosting.com/blog/how-to-fix-the-missing-mysql-extension-error-in-wordpress/)

**Step 1:** Check the PHP version.

Command to check PHP version: `php --version`

**Step 2:** Create info.php file with following code.

Code to add to new info.php file:
```html
<?PHP phpinfo(); ?>
```

**Step 3:** Restart your Apache server and then restart your PHP-FPM service.

Command to restart Apache: `service httpd restart`

Command to restart PHP-FPM service: `systemctl restart php-fpm`

URL to get to admin settings of WordPress server: http://(IP address)/wp-admin

URL to get to WordPress Homepage: http://(IP address)

TIP: Under the root/(name of database) directory, make sure to delete the default index.html file!

## **You did it!**

Yay! You successfully installed WordPress on your CentOS server! I'm proud of you!