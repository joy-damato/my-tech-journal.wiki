# Week 10: Network Discovery Lab

## Exercise 1 Network Information

SUBMISSION: Open a command prompt and run the command

ipconfig /all

and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.

**LAN:** **184.171.158.103**

**IP address:** **184.171.158.103**

**Physical address:** **E0-D4-E8-84-A4-9F**

**Subnet mask:** **255.255.255.0**

**Default gateway:** **184.171.158.250**

Nmap allows the usage of a range of IP address, where a range is specified with a hyphen between the lower number and the upper number in the range. These ranges can be used in any of the dotted quad numbers that make up the IPv4 address. Here are two examples for a Class C (/24) range and a Class B (/16) range.

NOTE: When you are performing a port scan, it is imperative you only scan IP addresses that are within the "SCOPE" of your assessment. Port scans are not illegal, UNLESS it causes a disruption of service. A simple port scan can disrupt some types of network services. It is best to double-check to ensure you are typing the proper IP addresses or address ranges before you run the scan.

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

**192.168.1.33 - 192.168.1.62**

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

**192.168.4.1 - 192.168.4.254**

## Using ZenMap

Start Zenmap and set the Target to the range of your network and set the “Profile” to Ping Scan.  In the first submission, type in your IP and subnet mask into the website:  http://www.subnet-calculator.com/ to complete the rest of the lab.

SUBMISSION: What is the nmap command displayed in the Command window?

**nmap -sn 184.171.158.1 - 184.171.158.254**

SUBMISSION: Look at the Nmap Options Summary Page. What does the option –sn specify?

**-sn means ping scan**

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

The number of hosts scanned: **2 hosts**

The number that are up: **0 are up**

How long the scan took: **9.17 seconds**

## Quick Scan

Change the Profile to Quick Scan.

SUBMISSION:What is the nmap command displayed in the Command window?

**nmap -T4 -F 184.171.158.1 - 184.171.158.254**

SUBMISSION: Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?

**-T4 means set timing template and -F means fast mode**

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results (use the table below) including:

The number of hosts scanned: **2 hosts**

The number that are up: **0 are up**

How long the scan took: **9.23 seconds**

Explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?: **For me, there was nothing different. The number of hosts and number of hosts that are up were both the same. The only difference was how long the scan took by a difference of 0.06 seconds.**

## Regular Scan

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Regular Scan.

SUBMISSION: What is the nmap command displayed in the Command window? 

**nmap 184.171.158.1 - 184.171.158.254**

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

The number of hosts scanned: **2 hosts**

The number that are up: **0 are up**

How long the scan took: **9.19 seconds**

The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”): **The only difference was how long the scan took again which was a difference of 0.04 seconds.**

## Service and OS Detection

The Intensive Scan Profile and Quick Scan Plus profile each do both Service and OS detection although in different ways. 

SUBMISSION: Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.

### Intense Scan

Command: **nmap -T4 -A -v 184.171.158.1 - 184.171.158.254**

-A option: **Enable OS detection, version detection, script scanning, and traceroute**

-v option: **Increase verbosity level**

### Quick Scan Plus 

Command: **nmap -sV -T4 -O -F --version-light 184.171.158.1 - 184.171.158.254**

-sV option: **Probe open ports to determine service/version info**

-O option: **Enable OS detection**

--version-light: **Limit to most likely probes (intensity 2)**

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Quick Scan Plus

Click Scan and wait for your scan to complete.

Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).

**2 hosts are open for me**

Why did we start this assignment with a ping scan first?

**We started this assignment with a ping scan first because it was the most basic protocol to see how many hosts we have on our system and how many are up.**
