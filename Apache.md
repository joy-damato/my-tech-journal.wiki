# Apache Lab

**Summary:** The objectives of this lab is the setup web01, install httpd, configure httpd, and join web01 to the AD domain.

**Reflection:** 

**How to join Linux Domain:** 

Command to join realm: realm join --user=(active directory admin user)@joy.local joy.local

Command to list joined realms: realm list

**Apache Installation and firewall-cmd Configuration:** 

systemctl enable httpd This will enable the server to auto-start on boot.

systemctl start httpd This will start the service.

systemctl status httpd This will allow you to see the status of the Apache service.

systemctl reload httpd This will reload the current Apache configuration.

systemctl restart httpd This will restart the Apache server.

firewall-cmd --add-service=http --permanent This will add a firewall rule for port 80 (HTTP).

firewall-cmd --add-service=https --permanent This will add a firewall rule for port 443 (HTTPS).

firewall-cmd --reload This will update the firewall to apply the changes.

firewall-cmd --list-services This will allow you to see what services are allowed through the firewall.

firewall-cmd --list-all This will allow you to see what services are allowed through the firewall and ports.

firewall-cmd --add-port=80/tcp --permanent Alternative to the first one. This specifies port instead of service.

# [Good Resource](https://github.com/Chromosom3/TechNotes/wiki/Setting-up-Apache-Web-Server-(SYS-255))