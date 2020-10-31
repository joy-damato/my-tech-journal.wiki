# Week 9 Journal
## Chapter 13: Networking

**Networking Overview:**

Types of Networks
| Network Type | Description |
| ------------ | ----------- |
| Personal area network (PAN) | Personal devices such as keyboard, mouse, TV, cell phone, laptop, desktop, mobile device, and pocket video games that can communicate in close proximity through a wired or wireless network. Using a Bluetooth keyboard with a PC is an example of a PAN. |
| Local area network (LAN) | A group of devices that can share resources in a single area, such as a room, home, or building. The most common type of LAN is Ethernet. A LAN can be wired or wireless. The computers in a networked classroom are an example of a LAN. |
| Metropolitan area network (MAN) | Connectivity between sites within the same city. A MAN connects multiple LANs. MANs can be wireless or can use fiber-optic cable. Multiple college campuses connected in a city are an example of a MAN. |
| Wide area network (WAN) | Connectivity between LANs on a large geographic scale. Two remote locations that have connectivity between them as a part of the company network are a WAN. |
| Wireless LAN (WLAN) | A wireless network that consists of an access point and some wireless devices including laptops, tablets, and smartphones. A wireless network can be short range, such as when Bluetooth is used, or have wider coverage, as in a wireless network for a home or business. Wireless bridges might be used to connect devices between two buildings. |
| Wireless WAN (WWAN) | Wireless connectivity for a larger geographic area, using a mix of technologies, such as cellular or WiMAX. |
| Wireless mesh network (WMN) | Wireless connectivity that is especially good in emergency situations because WMNs do not require traditional access points, pass data between peer radio devices, and can be used over large distances. |

**Copper Media:**

- STP
  - Stands for shielded twisted pair
  - Network cable with extra foil to prevent outside noise from interfering with data on the cable
- UTP
  - Stands for unshielded twisted pair
  - The most common network cable
  - Comes in different categories for different uses
- Twisted pair cable
  - Network cable made of eight copper wires twisted into four pairs
  - Can be shielded or unshielded

UTP Cable Categories
| Category | Description |
| -------- | ----------- |
| Cat 3 | Mainly installed for telephone systems in many office buildings. Commonly called voice-grade cable but has the capability to run up to the older 10 Mbps Ethernet or 16 Mbtps Token Ring topology speeds. |
| Cat 5 | No longer a recognized standard; replaced by Cat 5e. |
| Cat 5e | Known as cat 5 enhanced. Can be used with 10BaseT, 100BaseT, and 1000BaseT (Gigabit) Ethernet networks. Cables are rated to a max of 328 feet (100 meters). However, Ethernet cabling from the end device to the network device normally consists of three runs: (1) the cable from a patch panel to the wall at a maximum of 295 feet (90 meters), (2) the 16-foot (5 meter) maximum path cable from the wall to a network device, and (3) a 16-foot (5 meter) patch cable from a patch panel to a switch. The total length of cable from device to patch panel is 328 feet (100 meters). Supports frequencies up to 100 MHz per pair (speeds up to 1 Gbps). |
| Cat 6 | Supports Gigabit Ethernet better than Cat 5e but uses larger-gauge (thicker) cable. Supports frequencies up to 250 MHz per pair (speeds up to 1 Gbps). more stringent specifications to prevent crosstalk (signals from one wire going over into another wire). Commonly used in industry. |
| Cat 6a | Supports 10GBaseT Ethernet and frequencies up to 500 MHz (speeds up to 10 Gbps). |
| Cat 7 | Backward compatible with Cat 5e and 6. Supports 1010GBaseT Ethernet and frequencies up to 600 MHz (speeds up to 10 Gbps). |

- Plenum cable
  - A type of cable that is treated wit fire-retardant materials so that it is less of a fire risk
- PVC
  - Stands for polyvinyl chloride
  - Cable that has a lasting insulation or jacket that is cheaper and easier to install than plenum cable
  - It can have flame-retardant added
- RJ-45
  - A type of conductor used on Ethernet network cards and ports
  - Used to connect a device to a wired network
- RJ-11
  - A type of conductor used with analog modems and traditional phone jacks
- Straight-through cable
  - A network cable that uses twisted pair copper wires and RJ-45 connectors at each end
  - The cable uses the same pinout
  - Also known as a patch cable
- T568A
  - An ANSI/TIA/EIA Ethernet network cabling standard
- T568B
  - An ANSI/TIA/EIA Ethernet network cabling standard
- Crossover cable
  - Cabling that connects two like devices
  - For example: two computers, two switches, two routers
- Cable stripper
  - A tool used to cut away the sheathing over a cable's copper wire
- Wire stripper
  - A tool used when adding a connector to a network cable
- Crimper
  - A tool that permanently attaches an RJ-45 or RJ-11 connector to a copper core cable
- Cable tester
  - A tester that checks coaxial and UTP cable ends (depending on the model) to determine if cable terminals are suitable for use
- Patch panel
  - Used with twisted pair cable as a central location to which network cables terminate
  - It mounts in a network wiring rack, has network ports on the front, and has wiring connected to the back to provide network connectivity

**Ethernet Concepts:**

- Half duplex
  - A serial device setting that enables either the sending or the receiving device to send data, one device at a time
  - On a cable, the capability to transmit in both directions but not at the same time
- Fiber
  - a type of cable made of plastic or glass that carries data using light

Ethernet Standards
| Ethernet Type | Description |
| ------------- | ----------- |
| 10BaseT | 10 Mbps over Cat 3 or Cat 5 UTP cable |
| 100BaseT | 100 Mbps over cat 5 or higher UTP cable |
| 1000BaseT | Also known as Gigabit Ethernet; 1,000 Mbps or 1 Gbps over Cat 5 or higher UTP cable |
| 1000BaseSX | 1 Gbps using multi-mode fiber |
| 1000BaseLX | 1 Gbps using single-mode fiber |
| 10GBaseSR | 10 Gbps over multi-mode fiber |
| 10GBaseLX4 | 10 Gbps over multi-mode and single-mode fiber |
| 10GBaseLR | 10 Gbps up to 6.2 miles (10 km) using single-mode fiber |
| 10GBaseER | 10 Gbps up to 24.85 miles (40 km) using single-mode fiber |
| 10GBaseT | 10 Gbps over UTP (Cat 6 or higher) or STP cable |

**The OSI Model:**

- OSI model
  - Stands for Open Systems Interconnect model
  - A standard for information transfer across a network that was developed by the International Standards Organization
  - The model has seven layers; each layer uses the layer below it, and each layer provides some function to the one above it

OSI Model
| OSI Model Layer | Description |
| --------------- | ----------- |
| Application | Provides network services (file, print, and messaging) to any software application running on the network. Firewalls operate at this layer. |
| Presentation | Translates data from one character set to another. |
| Session | Manages the communication and synchronization between network devices. |
| Transport | Provides the mechanisms for how data is sent, such as reliability and error correction. |
| Network | Provides path selection between two networks. Routers reside at the network layer and send data toward the destination network. Encapsulated data at this later is called a packet. Multilayer switches can operate at this layer. |
| Data link | Encapsulates bits into frames. Can provide error control. A MAC address is at this layer. layer 2 switches operate at this layer. |
| Physical | Defines how bits are transferred and received. Defines the network media, connectors, and voltage levels. Data at this level is called bits. Hubs, cables, and NICs operate at this level. |

**The TCP/IP Model:**

- Network protocol
  - A data communication language
- TCP/IP
  - Stands for Transmission Control Protocol/Internet Protocol
  - The most widely used network protocol stack for connecting to the Internet
  - Developed by the Defense Advanced Research Projects Agency in the 1970s
  - It is the basis of the Internet

TCP/IP Model Layers
| TCP/IP Model Layer | Description |
| ------------------ | ----------- |
| Application | TCP/IP-based application layer protocols format data specific for the purpose; equivalent to the application, presentation, and session layers of the OSI model. Protocols include HTTP, Telnet, DNS, HTTPS, FTP, TFTP, TLS, SSL, POP, SNMP, IMAP, NNTP, and SMTP. |
| Transport | Transport layer protocols add port numbers in the header, so the computer can identify which application sends the data. When data returns, this port number allows the computer to determine into which window on the screen to place the data. Protocols include TCP and UDP. |
| Internet | Sometimes called the internetwork layer, IP is the most common Internet layer protocol. IP adds a source and destination IP address to uniquely identify the source and destination network devices. An IP address is a unique 32- or 128-bit number assigned to a NIC. |
| Network access | Called link layer in the original RFC (Request for Comments). Defines how to format the data for the type of network used. For example, if Ethernet is used, an Ethernet header, including unique source and destination MAC address, will be added here. A MAC address is a unique 48-bit hexadecimal number burned into a chip on the NIC. The network access layer would define the type of connector used and put the data onto the network, whether it be voltage levels for 1s and 0s on the copper cable or pulses of light for fiber. |

Devices and the OSI and TCP/IP Models
| Network Devices | OSI Layer | TCP/IP Layer | Description |
| --------------- | --------- | ------------ | ----------- |
| Router, wireless router | Network | Internet (internetwork) | Connects two or more networks |
| Switch, wireless access point, wireless bridge | Data link | Network Access | A switch connects devices to a LAN and learns MAC addresses. An access point connects wireless devices to form a WLAN. A wireless bridge connects two networks. |
| Hub, wireless antenna, cable, connectors | Physical | Network access | A hub connects devices to a LAN> An antenna receives wireless signals. A cable connects a device to a wired network. A connector attaches to a cable. |

**More IPV4 Addressing:**

- Network number
  - The portion of an IP address that represents which network the computer is on
- Host address
  - A portion of an IP address that represents the specific network device
- Broadcast address
  - An IP address that communicates with all devices on a particular network
- VLAN
  - Stands for virtual local area network
  - A switch technology that allows assignment of ports to a specific VLAN number, thus creating separate networks so that the devices that connect to ports assigned to one VLAN number cannot see devices that connect to switch ports assigned to a different VLAN number
- Subnet mask
  - A number a computer uses to determine which part of an IP address represents the network and which portion represents the host

IP Address Information
| Class | First Number | Network/host Number | Subnet Mask |
| ----- | ------------ | ------------------- | ----------- |
| A | 0-127 | N.H.H.H | 255.0.0.0 |
| B | 128-191 | N.N.H.H | 255.255.0.0 |
| C | 192-223 | N.N.N.H | 255.255.255.0 |

- CIDR
  - Stands for classless interdomain routing
  - A type of subnet mask that does not have a classful boundary
  - A method of allocating IP addresses based on the number of host addresses needed for a particular network

**Wireless Networks Overview:**

- Wireless networks
  - Networks that transmit data over air using either infrared (1 THz to 400 THz range) or radio frequencies (2.4 GHz or 5 GHz range)
  - Most wireless networks in homes and businesses use radio frequencies
  - Operate at Layers 1 and 2 of the OSI model

**Wireless Network Standards:**

IEEE 802.11 Standards
| Standard | Purpose |
| -------- | ------- |
| 802.11a | Came after the 802.11b standard. Has speeds up to 54 Mbps but is incompatible with 802.11b. Operates in the 5 Ghz range. |
| 802.11b | Operates in the 2.4000 and 2.4835 GHz radio frequency ranges, with speeds up to 11 Mbps. |
| 802.11e | Provides standards related to quality of service. |
| 802.11g | Operates in the 2.4 GHz range, with speeds up to 54 Mbps, and is backward compatible with 802.11b. |
| 802.11i | Relates to wireless network security and includes AES (Advanced Encryption Standard) for protecting data. |
| 802.11n | Operates in the 2.4 and 5 GHz ranges and is backward compatible with the older 802.11a, b, and g equipment. Speeds up to 600 Mbps using MIMO antennas. Maximum of four simultaneous data streams. |
| 802.11ac | Operates only in the 5 GHz range, which makes it backward compatible with 802.11n and 802.11a. Speeds up to 6.93 Gbps. Maximum of eight simultaneous data streams using MU-MIMO antennas. |
| 802.11ad | Also known as WiGig and works in the 60 GHz range. Speeds up to 6.76 Gbps. |

**Bluetooth:**

- Bluetooth
  - A wireless technology for PANs
  - Supports both data and voice transmissions
  - Up to eight Bluetooth devices can be connected in a piconet or PAN (a small network)

**Wireless Network Components:**

Common Wireless Devices
| Wireless Device | Description |
| Access point (AP) | The central connection point for a wireless network. Coordinates wireless access for wireless devices. Commonly connects to a wired network. |
| Wireless bridge | A physical device or software that connects two or more networks. Could connect a wireless network to a wired network. An example of a wireless bridge is a building where all devices connect wirelessly to he bridge. The bridge connects to the wired network, which eventually connects to the Internet. Many access points or wireless routers can be placed in bridged mode. |
| wireless NIC | Integrated into a wireless device, such as a laptop, smartphone, or tablet. |
| Wireless router | An AP/router device that normally has both wireless capability and a few wired Ethernet ports. |

- Router/switch functionality
  - A common wireless device in a small office home office (SOHO) environment that connects multiple networks such as the home network to the Internet (the routing function) and also allows multiple integrated switch ports for fast wired connectivity (the switch function)

**Wireless Network Design:**

- Infrastructure mode
  - A type of wireless network that contains an access point for wireless devices to be connected together
- Ad hoc mode
  - A type of wireless configuration in which two 802.11 wireless devices can make a wireless network without the use of an access point
- SSID
  - Stands for service set identifier
  - A set of up to 32 alphanumeric characters used in wireless networks to differentiate between networks
- Repeater
  - A network device that boost the network signal
  - Network switches are repeaters
  - wireless repeaters boost the wireless signal to extend the wireless network
- Wireless extender
  - Another name for a wireless repeater that increases the size of a wireless network
- PoE
  - Stands for power over Ethernet
  - A method of powering a remote device through an Ethernet switch or a patch panel
- PoE switch
  - A switch that has the ability to provide power to devices such as access points or IP phones through the Power over Ethernet standard
- PoE injector
  - A method of providing power to a remote device using an injector when a PoE switch or patch panel is not available
- Channel ID
  - Used in wireless networks to define the frequency used to transmit and receive
- Channel
  - A specific number that signifies the frequency used by a wireless device to transmit and receive
  - Also called a channel ID

Wireless Frequency Channels
| Channel ID Number | Frequency (in GHz) |
| ----------------- | ------------------ |
| 1 | 2.412 |
| 2 | 2.417 |
| 3 | 2.422 |
| 4 | 2.427 |
| 5 | 2.432 |
| 6 | 2.437 |
| 7 | 2.442 |
| 8 | 2.447 |
| 9 | 2.452 |
| 10 | 2.457 |
| 11 | 2.462 |