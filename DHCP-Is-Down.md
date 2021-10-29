# DHCP is Down Assignment

**Summary:** The DHCP server has been stolen from the server room. DHCP needs to be deployed in Windows and needs to work exactly the same way as the old DHCP server.

**Reflection:** I thought this assignment was not bad except for when I got stuck on the "Address Leases" part because the workstation was not showing up. I eventually had stop the DHCP services running on the AD virtual machine from the DHCP screen and my DHCP IP address was resolved, making workstation's lease able to pop up. Overall, had some trouble but eventually figured it out.

**How to Configure the Windows DHCP Server and any other Management Components:** 

To add DHCP server: "Add Roles and Features"

Under DHCP tab on left side, right-click the server you want and click DHCP manager to add servers and create scopes.

Scopes: need range, default gateway, and DNS server IP addresses