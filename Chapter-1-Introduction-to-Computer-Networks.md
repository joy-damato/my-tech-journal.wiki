# Chapter 1: Introduction to Computer Networks

**1-1 Introduction:**

- LAN
  - Local area network

**1-2 Network Topologies:**

- Protocol
  - Set of rules established for users to exchange information
- Topology
  - Architecture of a network
- Token Ring topology
  - A network topology configured in a logical ring that complements the token passing protocol
- Token Passing
  - A technique in which an electrical token circulates around a network
  - Control of the token enables the user to gain access to the network
- IEEE
  - Institute of Electrical and Electronics Engineers
  - One of the major standards-setting bodies for technological development
- Deterministic
  - A type of network in which access to the network is provided at fixed time intervals
- Token Ring hub
  - A hub that manages the passing of the token in a Token Ring network
- Bus topology
  - A system in which the computers share the media (coaxial cable) for data transmission
- Star topology
  - The most common networking topology in today's LANs
  - Where all networking devices connect to a central switch or hub
- Hub
  - Device that broadcasts the data it receives to all devices connected to its ports
- Multiport repeater
  - Another name for a hub
- Broadcast
  - Transmission of data by a hub to all devices connected to its ports
- Switch
  - A device that forwards a frame it receives directly out the port associated with its destination address
- Ports
  - The physical input/output interfaces to networking hardware
- Mesh topology
  - A topology in which all networking devices are directly connected to each other

**1-3 The OSI Model:**

- OSI
  - Stands for Open Systems Interconnection
- OSI Model
  - A seven-layer model that describes network functions

Summary of the OSI Layers
| Layer | Function | Examples |
| ----- | -------- | -------- |
| 7. Application | Support for applications | HTTP, FTP, SMTP (email) |
| 6. Presentation | Protocol conversion, data translation | ASCII, JPEG |
| 5. Session | Establishes, manages, and terminates sessions | NFS, SQL |
| 4. Transport | Ensures error-free packets | TCP, UDP |
| 3. Network | Provides routing decisions | IP, IPX |
| 2. Data link | Provides for the flow of data | MAC addresses |
| 1. Physical | Signals and media | NICs, twisted-pair cable, fiber |

- Physical layer
  - Layer 1 of the OSI model
  - Provides the electrical and mechanical connection to the network
- Data link layer
  - Layer 2 of the OSI model
  - Handles error recovery, flow control (synchronization), and sequencing
- Network layer
  - Layer 3 of the OSI model
  - Accepts outgoing messages and combines messages or segments into packets
  - Adding a header that includes routing information
- Transport layer
  -  Layer 4 of the OSI model
  - Concerned with message integrity between source and destination
- Session layer
  - Layer 5 of the OSI model
  - Provides the control functions necessary to establish, manage, and terminate the connections
- Presentation layer
  - Layer 6 of the OSI model
  - Accepts and structures the messages for the application
- Application layer
  - Layer 7 of the OSI model
  - Interacts with application programs that incorporate a communication component such as your Internet browser and email

**1-4 The Ethernet LAN:**

- CSMA/CD
  - Carrier sense multiple access with collision avoidance
- Frame
  - A data packet that provides grouping of the information for transmission
- Components of the Ethernet Packet Frame
  - Preamble
    - An alternating pattern of 1s and 0s used for synchronization
  - Start frame delimiter
    - A binary 8-bit sequence of 10101011 that indicates the start of a frame
  - Destination MAC address and source
    - The unique media access control address associated with each computer's Ethernet network interface card (NIC) or network adapter
  - MAC address
    - The associated MAC address
    - 6 bytes (12 hex characters) in length
  - Length/type
    - An indication of the number of bytes in the data field if this value is less than 1500
  - Data
    - The variable length of data being transferred from the source to the destination
  - Pad
    - A field used to bring the total numbers of bytes up to the minimum of 64 if the data field is less than 64 bytes
  - Frame check sequence
    - A 4-byte CRC value used for error detection
    - Performed on the bits from the destination MAC address through the Pad fields
    - If an error is detected, the frame is discarded
- NIC
  - Stands for network interface card
  - Electronic hardware used to interface a computer to a network
- MAC address
  - A unique 6-byte address assigned by the vendor of a network interface card
- OUI
  - Stands for organizationally unique identifier
  - The first 3 bytes of the MAC address that identifies the manufacturer of the network hardware
- Ethernet, physical, hardware, or adapter address
  - Other names for the MAC address
- ipconfig/all
  - A command that enables the MAC address information to be displayed from the command prompt
- IANA
  - Stands for Internet Assigned Numbers Authority
  - The agency that assigns IP addresses to computer networks
- IP address
  - A unique 32-byte address that identifies on which network a computer is located and differentiates the computer from all other devices on the same network

The Classes of IPv4 Networks
| Class | Description | Examples of IP Numbers | Maximum Numbers of Hosts |
| ----- | ----------- | ---------------------- | ------------------------ |
| Class A | Governments, very large networks | 44.x.x.x | 2^24=16,777,214 |
| Class B | Midsize companies, universities, and so on | 128.123.x.x | 2^16=65,534 |
| Class C | Small networks | 192.168.1.x | 2^8=254 |
| Class D | Reserved for multicast groups | 224.x.x.x | not applicable |

The Address Range for Each Class of Network
| Class | Range |
| ----- | ----- |
| Class A | 0.0.0.0 to 127.255.255.255 |
| Class B | 128.0.0.0 to 191.255.255.255 |
| Class C | 192.0.0.0  to 223.255.255.255 |
| Class D | 224.0.0.0 to 239.255.255.255 |

- Network number
  - The portion of an IP address that defines which network an IP packet is originating from or being delivered to
- Host number
  - The portion of an IP address that defines the location of a networking device connected to the network
- Host address
  - Another term for host number
- ISP
  - Stands for internet service provider
- Private addresses
  - IP addresses set aside for use in private intranets
- Intranet
  - An internal network that provides file and resource sharing but is not accessed from the Internet
- IP internetwork
  - A network that uses IP addressing for identifying devices connected to the network
- TCP/IP
  - Stands for Transmission Control Protocol/Internet Protocol
  - The protocol suite used for internetworks such as the Internet

**1-5 Home Networking:**

- Wired network
  - A network that uses cables and connectors to establish the network connection
- Wireless network
  - A network that uses radio signals to establish the network connection

Wired and Wireless Network Advantages and Disadvantages
| | Advantages | Disadvantages |
| Wired network | Faster network data transfer speeds (within the LAN), relatively inexpensive to set up, the network is not susceptible to outside interference | The cable connection typically require the use of specialized tools, the cable installation can be labor-intensive and expensive |
| Wireless network | User mobility, simple installations, no cables | Security issues, the data transfer speed within the LAN can be slower than in the wired networks |

- Wi-Fi
  - Stands for wireless fidelity
  - Abbreviated name for the Wi-Fi Alliance
    - An organization that tests and certifies wireless equipment for compliance within the 802.11x standards
- Wireless router
  - A device used to interconnect wireless networking devices and to give access o wired devices and establish the broadband Internet connection to the ISP
- Range extender
  - A device that relays the wireless signals from an access point or wireless router into areas with a weak signal or no signal at all
- Hotspot
  - A limited geographical area that provides wireless access for the public
- SSID
  - Stands for service set identifier
  - A name that is used to identify your wireless network
  - Used by your access point or wireless router to establish an association
- Firewall protection
  - A type of protection used to prevent unauthorized access to your network
- SPI
  - Stands for stateful packet inspection
  - A type of firewall that inspects incoming data packets to make sure they correspond to an outgoing request
- VPN
  - Stands for virtual private network
  - A secure network connection that helps protect your LAN's data from being observed by outsiders
- NAT
  - Stands for network address translation
  - A technique that involves translating a private IP address to a public address for routing over the Internet
- Overloading
  - A process in which NAT translate a home network's private IP addresses to a single public IP address
- PAT
  - Stands for port address translation
  - A technique that involves tracking a port number with the client computer's private address when translating to a public address
- Port forwarding (port mapping)
  - An application of NAT in which packets from one IP address/port number are redirected to another

**1-6 Assembling an Office LAN:**

- CAT6 (category 6)
  - Twisted-pair cable capable of carrying up to 1000MBPS (1 gigabit) of data up to a length of 100 meters
- RJ-45
  - The 8-pinmodular connector used with CAT6/5e/5 cable
- Mbps
  - Abbreviation for megabits per second
- Numerics
  - Numerical representations
- Ports
  - Interfaces for networking devices
- Crossover
  - Cable in which the transmit and receive signal pairs are crossed to properly align the transmit signal on one device with the receive signal on the other device
- Straight-through
  - An input in which the transmit and receive signal pairs are aligned end-to-end
- Uplink port
  - A port that allows the connection of a switch to another switch without requiring a crossover cable
- Link light
  - An indicator on a switch or hub that shows whether the transmit and receive pairs are properly aligned
  - Link integrity test
  - A test used to verify that a communication link between two Ethernet devices has been established
- Link pulses
  - Pulses sent by two connected devices via the twisted-pair cables when data is not being transmitted to indicate that the ink is still up

**1-7 Testing and Troubleshooting a LAN:**

- ping
  - Command used to test that a device on the network is reachable
- ICMP
  - Stands for Internet Control Message Protocol
  - which verifies that messages are being delivered
- ipconfig
  - A command used to display a computer's address