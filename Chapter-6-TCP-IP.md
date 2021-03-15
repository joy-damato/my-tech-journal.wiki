# Chapter 6 - TCP/IP

**6-1 Introduction:**

- NCP
  - Network control protocol
- ARPANET
  - Stands for advanced research projects agency network

**6-2 The TCP/IP Layers:**

The Four Layers of the TCP/IP Model:
| Layer | Purpose of the Layer |
| ----- | -------------------- |
| Application Layer | Defines the applications used to process requests and which ports and sockets are used |
| Transport Layer | Defines the type of connection established between hosts and how acknowledgements are sent |
| Internet Layer | Defines the protocols used for addressing and routing the data packets |
| Network Interface Layer | Defines how the host connects to the network |

- Well-known ports
  - Ports reserved by ICANN
- ICANN
  - Internet Corporation for Assigned Names and Numbers

Port Number Assignments:
| Port Numbers | Description |
| ------------ | ----------- |
| 1-1023 | The well-known ports |
| 1024-49,151 | Registered ports |
| 49,152-65,535 | Private ports |

Common Applications and Their Port Numbers:
| Transport Protocol | Port Number | Application | Description |
| ------------------ | ----------- | ----------- | ----------- |
| TCP | 20 (data port), 21 (command/control port) | FTP | File Transfer Protocol |
| TCP | 22 | SSH | Secure Shell |
| TCP | 23 | Telnet | Virtual terminal connection |
| TCP | 25 | SMTP | Simple Mail Transfer Protocol |
| TCP/UDP | 53 | DNS | Domain Name Service |
| UDP | 67, 68 | (BOOTP-Server) | Dynamic Host Control Protocol (DHCP) |
| UDP | 69 | TFTP | Trivial File Transfer protocol |
| TCP/UDP | 80 | HTTP | Hypertext Transfer protocol |
| TCP | 110 | POP3 | Post Office Protocol |
| TCP | 123 | NTP | Network Time Protocol |
| UDP, TCP | 137-138 (UDP), 139 (TCP) | NetBIOS | Network Basic Input/Output System |
| TCP | 143 | IMAP | Internet Message Access Protocol |
| UDP | 161 | SNMP | Simple Network Management Protocol |
| TCP/UDP | 389 | LDAP | Lightweight Directory Access Protocol |
| TCP | 443 | HTTPS | Secure HTTP |
| TCP | 445 | SMB | Server Message Block |
| TCP/UDP | 636 | LDAP over SSL | Lightweight Directory Access Protocol over Secure Sockets Layer |
| UDP | 1701 | L2TP | Layer 2 Tunneling Protocol |
| TCP | 1720 | H.323/Q.931 | Voice over IP |
| TCP/UDP | 1723 | PPTP | Point-to-Point Tunneling Protocol | 
| TCP/UDP | 2427/2727 | MGCP | Media Gateway Control Protocol |
| TCP/UDP | 3389 | RDP | Remote Desktop Protocol |
| UDP | 5004/5005 | RTP | Real-time Transport Protocol |
| TCP/UDP | 5060/5061 | SIP | Session Initiation Protocol (which is involved in making and delivering phone calls) |
| TCP/UDP | 5900 | VNC | Virtual Network Computing for Remote Desktop |

- Transport Layer Protocols
  - Protocols that define the type of connection established between hosts and how acknowledgments are sent
- TCP
  - Transport Control Protocol
- Connection-Oriented Protocol
  - A type of protocol that establishes network connections, manages the delivery of data and terminates connections
- SYN
  - Synchronizing packet
- SYN ACK
  - Synchronizing acknowledgment packet
- ACK
  - Acknowledgement packet
- UDP
  - User Datagram Protocol
- Internet Layer
  - The layer of the TCP/IP model that defines the protocols used for addressing and routing data packets
- IP (Internet Protocol)
  - A protocol that defines the addressing used to identify the source and destination addresses of data packets being delivered over an IP network
- ARP
  - Stands for address resolution protocol
  - Used to map an IP address to a MAC address
- IGMP
  - Internet Group Message Protocol
- Multicasting
  - A process in which one host sends data to many destination hosts
- Multicast addresses
  - The addresses used to send multicast data packets
- Network Interface Layer
  - The layer of the TCP/IP model that defines how a host connects to a network

**6-4 IPv4 Addressing:**

- IPv4
  - The IP version currently being used on the Internet
- Classes A, B, C, D, and E
  - The five classes of IPv4 addresses

IPv4 Address Classes and Address Range:
| Class | IP Address Range |
| ----- | ---------------- |
| A | 0.0.0.0-127.255.255.255 |
| B | 128.0.0.0-191.255.255.255 |
| C | 192.0.0.0-223.255.255.255 |
| D | 224.0.0.0-239.255.255.255 |
| E | 240.0.0.0-254.255.255.255 |

- Non-Internet ROutable IP Addresses
  - IP addresses that cannot be routed on the Internet
- RIRs
  - Stands for Regional Internet registries
  - IANA-designated governing organizations responsible for IP address allocation by geographic location
- ARIN
  - American Registry for Internet Numbers

**6-5 Subnet Mask:**

- Subnet Mask
  - A number that identifies the network/subnet portion of an IP address

**6-6 CIDR Blocks:**

- Classful
  - Indicates that IP and subnet addresses are within the same network
- Supernetting
  - A technique that allows multiple networks to be specified by one subnet mask
- CIDR
  - Classless interdomain routing
- Prefix length notation
  - A shorthand technique for writing the subnet mask in which class boundaries are not crossed
- CIDR block
  - The grouping of two or more class networks together
  - Also called supernetting
- Supernets
  - Groupings of two or more class networks together
  - Also called CIDR blocks

**6-7 IPv6 Addressing:**

- IPv6
  - IP version 6
- IPng
  - IP next generation
- Full IPv6 address
  - An address in which all 32 hexadecimal positions contain a blue other than 0
- Unicast address
  - An address that is used to identify a single network interface address, with data packets sent directly to the computer with the specified IPv6 address
- Multicast address
  - An address that is used to send data packets to an entire group of networking devices, such as a group of routers running the same routing protocol
- Anycast address
  - An address obtained from a list of addresses
- Link-local address
  - An address that is designed to be used for and is limited to communications on the local link
- 6to4 prefix
  - A technique that enables IPv6 hosts to communicate over the IPv4 Internet
- Stateless Address Autoconfiguration (SLAAC)
  - An IPv6 technique that allows server-less basic network configuration of IPv6 computers