# Linux File Permissions Assignment

**Summary:** An understanding of basic linux user, group, and file permissions is necessary to build, deploy and secure linux systems. The companion video and our friends at google should provide enough information for you to properly secure the /accounting and /management directories on dhcp01.

[Companion Video](https://drive.google.com/file/d/1Ik1D2q3U1UK0SnsT51dQCxB-gfklBaPh/view)

**Reflection:** I thought this assignment/lab was not bad, especially when I used the companion video to get the commands that helped me through the lab. I got stuck a few times, especially when I thought I made the marketing and management directories because I specifically remember using the mkdir command but I just redid it and it worked. Overall, this wasn't a bad start to the two other assignments I have to do.

**Useful Commands:**

To add user:
- MUST BE IN ROOT
- use command "useradd (name of user)"

To change user's password:
- MUST BE IN ROOT
- use command "passed (name of user)"

To see user permissions through their directory:
- MUST BE IN ROOT
- use command "ls -ld /home/(name of user)"

To make group:
- MUST BE IN ROOT
- use command "groupadd (name of group)"

To change a user's permissions:
- MUST BE IN ROOT
- use command "usermod"

To assign user to a group:
- MUST BE IN ROOT
- use command "usermod -aG (group) (user)"

How to switch users:
- MUST BE IN ROOT
- use command "su - (name of user)"

To change groups on user's permissions:
- MUST BE IN ROOT
- use command "chgrp (name of group) (path of directory)"

