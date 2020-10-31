# Week 9: TCP View and Whois Lab
## Instructions: (Follow instructions carefully!)

Objective

In this lab you run some of the Windows Sysinternal tools dealing with processes, files and disks. Before running the tools you should read the pertinent sections in the Windows System Internals Administrators Reference.
Download and run the tools and answer the questions for each tool. The Download site for SysInternals is: https://technet.microsoft.com/en-us/sysinternals/bb545021.aspx

Preparation:
Run the tools on your Windows 10 host computer.
Submit to GitHub using the same format at Lab 1.

# Networking
## TCP View

TCP View allows you to look at the TCP and UDP connections or streams that have been run on your system. It also allows you to look at the process name and ID associated with the connection on your end. The application is different from Wireshark because it shows more low-level information such as which process is using the open socket. That is very, very valuable information. For every open port and process on your computer, you want to know the process that has it open and the path to the process (where the executable exists on the disk).

Preparation

Download TCP View from the Sysinternals website
Run TCP-View with administrative rights and answer these questions and post your results to your GitHub page for this lab.

SUBMISSION: Find the connection which has sent the most bytes and identify the following:

Process Name: **Chrome.exe aka Google Chrome**

Path to where the executable exists (include the path and explain what tools were used to find it): **C:\Program Files\Google\Chrome\Application**

**I used the search bar in the top right of the file explorer application and I looked up “chrome.exe” on This PC and it gave me the path of where to find the executable.**

Process ID: **9576**

Protocol: **UDP**

Remote Address: **151.101.116.133**

Remote Port: **https**

Approximate Bytes Sent: **2,181,890 bytes**

Approximate Bytes received: **665,873 bytes**

Include all of this information in your lab submission.
 
## WhoIs

Preparation

Download Whois from the Sysinternals website

WhoIs is a mature Internet program (typically Unix) that uses the DNS to lookup information about a domain name.
Open cmd.exe as an administrator and run whois64 champlain.edu.

SUBMISSION: Find the following in your Champlain whois query:

Name of Administrative Contact: **Chris North**

Email of Administrative Contact: **cnorth@champlain.edu**

Name of Technical Contact: **Wayne Buttles**

Phone number of Technical Contact: **+1.8028602710**

Primary Name Server: **ns.champlain.edu**

When the Domain Name expires: **July 31, 2021**

Post your results to your GitHub page for this lab.

SUBMISSION: Run whois on a site you frequently use. Submit the same information as above.

What To Submit:

TCP View details

Submission for the Champlain Whois information

Submission for the whois information on a website that you frequent
