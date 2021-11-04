# Apache Lab

**Summary:** The objectives of this lab is the setup web01, install httpd, configure httpd, and join web01 to the AD domain.

**Reflection:** I thought this lab was going to be difficult when we were going over it in class and I was right. I had trouble trying to join the realm and it was all because I used the wrong admin account. I also had some problems with the DHCP server, which was the lab before this one. I know that the instructions are not gonna get easier but I still had some trouble following them. Overall, it was just how I expected.

**How to join Linux Domain:** 

Command to join realm: realm join --user=(active directory admin user)@joy.local joy.local

Command to list joined realms: realm list

**Apache Installation and firewall-cmd Configuration:** 

Command to enable the server to auto-start on boot: systemctl enable httpd

Command to start the service: systemctl start httpd

Command to allow you to see the status of the Apache service: systemctl status httpd

Command to reload the current Apache configuration: systemctl reload httpd

Command to restart the Apache server: systemctl restart httpd

Command to add a firewall rule for port 80 (HTTP): firewall-cmd --add-service=http --permanent

Alternative command to the one above and specifies port instead of service: firewall-cmd --add-port=80/tcp --permanent

Command to add a firewall rule for port 443 (HTTPS): firewall-cmd --add-service=https --permanent

Command to update the firewall to apply the changes: firewall-cmd --reload

Command to allow you to see what services are allowed through the firewall: firewall-cmd --list-services

Command to allow you to see what services are allowed through the firewall and ports: firewall-cmd --list-all

# [Good Resource](https://github.com/Chromosom3/TechNotes/wiki/Setting-up-Apache-Web-Server-(SYS-255))