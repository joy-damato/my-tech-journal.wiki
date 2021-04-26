# Lab 13.1 - Layer 4 Activity

**Summary:** In this lab, we examined a web browser-based TCP connection from your Xubuntu client to a server of our choice.

**Reflection:** At first, I was struggling with getting a connection to a web server but then I finally got a connection to google.com. I did have something different than the provided video when we had to follow the TCP stream so I'm not sure what happened there. Overall, this lab was a bit confusing in the beginning but it all figured itself out in the end.

**Useful Commands:**

netstat --> Print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships

netstat -tupan --> use for list of all connections

netstat -tupan | grep (first two octets of IP address) --> use to see what specific ports connected to server/host and if they are listening or established connections