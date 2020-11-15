# Week 11 Tech Journal
## Chapter 18: Computer and Network Security

**Internet Security:**
- Rogue antivirus
  - A downloaded application that appears to help someone with a problem, but that is, in reality, a virus
- Windows Defender
  - A Windows application that detects spyware
- Disappearing files
  - A symptom of malware
- File permission changes
  - A symptom of malware
- Renamed system files
  - A symptom of malware
- Whitelist
  - A method of controlling access by permitting devices, access, services, people. apps, protocols, or websites through to a site or network device
- Blacklist
  - a method of denying access to a user, an app, a website, protocols, or devices into a company or particular network device
- DMZ
  - Stands for demilitarized zone
  - A network area that is separate from the corporate network but contains servers that are accessible to outside devices

**NAT/PAT:**
- NAT
  - Stands for network address translation
  - A method of conserving public IP addresses
  - Uses private IP addresses that become translated to public IP addresses
- Port mapping
  - The combination of one public address and a port number that represents one internal company host
  - Also called port address translation (PAT)

**Remote Access to Network Devices:**

Remote Access Protocols and Security Concerns
| **Remote Access Protocol** | **Description** | **Security Concerns** |
| -------------------------- | --------------- | --------------------- |
| RDP (Remote Desktop Protocol) | Created a peer-to-peer remote desktop connection from one computer to a remote computer. You might have to enable port forwarding and allow port 3389 in order to connect to the remote device. | Reported security issues should be taken into consideration before using RDP. |
| SSH (Secure Shell) | Uses port 22 to securely log in to a remote network device. | An alternative to Telnet that includes strong encryption within the secure channel created between devices. |
| Telnet | Uses port 23 to access a remote device on the network, such as a router, a server, an access point, or a switch. | Telnet uses clear text to send data and passwords. Telnet should not be used unless the network device supports no other remote access protocol. |

**Wireless Network Security Overview:**
- MDM policy
  - Stands for mobile device management policy)
  - A set of rules or recommendations related to mobile device security that might include password requirements, security requirements, procedures for a lost or stolen device, security breach process, or data storage recommendations
- Open authentication
  - Used in wireless networks
  - Allows a wireless device to send a frame to the access point with the sender's identity
- Shared key authentication
  - A method of authentication used in wireless networks that involves a group o characters that the wireless device and the access point have in common
- WEP
  - Stands for wired equivalent privacy
  - A type of encryption that is sometimes used in wireless networks
- WPA
 - Stands for WiFi protected access
  - A data encryption program that uses temporal key integrity protocol or advanced encryption standard to improve security
- TKIP
  - Stands for temporary key integrity protocol
  - A method of encryption that is an improvement over WEP because the encryption keys periodically change
- WPA2
  - Stands for WiFi protected access 2
  - An improvement over WPA that includes dynamic negotiation between the AP and the client for authentication and encryption algorithms
  - It is a common choice for securing wireless networks
- WPS
  - Stands for WiFi protected settings
  - A method used to easily configure a wireless device for the SSID and WPA2 security

**Questions:**

1) What is the native antivirus tool for Windows? How does it compare to other antivirus products?

Windows Defender and it is free and does not offer ton of bloatware.

2) Based on what you've learned about processes and how programs are managed in memory, is it a good idea or bad idea to restart a computer after a suspected infection?

It is a bad idea because if you have a suspected infection and you reboot, you can get a rootkit and it's not easy to delete the virus.

3) Why would you boot into Safe Mode to run an antivirus scan?

Malware can't load when the computer is booted into Safe Mode. 